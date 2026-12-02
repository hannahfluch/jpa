# JPA ORM Mapping

## Codebase Structure
```
main/…/domain -> User.java
main/…/richtypes -> Port.java
main/…/foundation -> DataConstraintViolationException.java
main/…/persistence -> UserRepository.java
main/…/persistence/converters -> PortConverter.java

test/…/richtypes -> PortTest.java
test/…/persistence -> UserRepositoryTest.java
test/…/persistence/converters -> PortConverterTest.java
```

## Testing

We use JUnit Jupiter for unit testing. Mind the following testing slices for Spring-based tests @DataJpaTest,
@WebMvcTest(UserController.class) or @JsonTest - all in solution: @SpringBootTest

All repositories, richtypes and converters must be tested exhaustively.

### Single Tests
```java
import static org.assertj.core.api.Assertions.*;
import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

@DataJpaTest
class UserRepositoryTest {

  private @Autowired UserRepository userRepository;

  @Test
  void can_save_and_reread() {
    // assign all mandatory attributes, for relationships: assign both sides to be safe
    var user = User.builder().build();

    // use saveAndFlush to test db constraints (not needed for exam)
    var saved = userRepository.save(user);

    // test all attributes (isSameAs, isEqualTo, isNotNull)
    assertThat(saved).isSameAs(user).extracting(User::getId).isNotNull();

    // more complext queries must be defined in the Repository.
    var reread = userRepository.getById(saved.getId());

    // test multiple attributes
    assertThat(reread).isSameAs(user).extracting(User::getId).isNotNull();    
  }
}
```

### Parameterized Tests

User for enums and other cases where it is easy to test multiple values. Null-case must all be tested!

```java

import static org.assertj.core.api.Assertions.*;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.provider.Arguments;
import org.junit.jupiter.params.provider.MethodSource;

@DataJpaTest
public class GamePlatformConverterTest {

  @ParameterizedTest
  @MethodSource("validMappings") // method name that supplies inputs
  void can_convert_valid(Character value, GamePlatform expectedPlatform) {
    var converter = new GamePlatformConverter();

    var converted = converter.convertToEntityAttribute(value);

    assertThat(converted).isNotNull().isEqualTo(expectedPlatform);

    var convertBack = converter.convertToDatabaseColumn(converted);

    assertThat(convertBack).isNotNull().isEqualTo(value);
  }
  
  private static Stream<Arguments> validMappings() {
    return Stream.of(
      Arguments.of('P', GamePlatform.PC),
      Arguments.of('Y', GamePlatform.PLAYSTATION),
      Arguments.of('X', GamePlatform.XBOX),
      Arguments.of('S', GamePlatform.SWITCH)
    );
  }

  @Test
  void cannot_convert_invalid() {
    var value = 'L';
    var converter = new GamePlatformConverter();
    assertThatThrownBy(() -> converter.convertToEntityAttribute(value)).isInstanceOf(DataConstraintViolationException.class);
  }
```

## Validation
Use Jakarta Validation at model and data transfer objects.
Annotations like:
- `@Email`
- `@FutureOrPresent / @PastOrPresent`
- `@Max`
- `@Min`
- `@NotBlank`: also enforces `@NotNull` and `@NotEmpty`
- `@NotEmpty`
- `@NotNull`
- `@Size`

In addition, constraints can be enforced on the database-level:
```java
@Column(unique=true)
private String email;
```
OR (for composite uniques):
```java
@Table(
	uniqueConstraints = { @UniqueConstraint(columnNames = 
	{ "personNumber", "isActive" }) // field-names
	})
class MyCoolTable { ... }
```

### Richtype Validation
Jakarta Validations are validated automatically on database insertion, in order to enforce it earlier, a custom validatior can be invoked in the richtypes constructor.

In practice, the validation function can be hidden behind a `SingleValue<T>` interface. The interface provides a default `validate(value)` method that validates the value using the default validator. If any constraint is violated, a `ConstraintViolationException` is thrown.

```java
/**
 * A rich type: wraps exactly one value and is valid from
 * its construction on.
 */
public interface SingleValue<T> {
    T value();
    /**
     * Checks a candidate against the Bean Validation
     * constraints on the {@code value} component. Call it
     * first in a compact constructor.
     */
    default void validate(T value) {
        var violations =
                ValidatorHolder.VALIDATOR.validateValue(
                        getClass(), "value", value);
        if (!violations.isEmpty()) {
            throw new ConstraintViolationException(
                    violations);
        }
    }
    // Created on first validation; keeps the Validator
    // out of the public API.
    final class ValidatorHolder {
        private static final Validator VALIDATOR =
                Validation.buildDefaultValidatorFactory()
                        .getValidator();
        private ValidatorHolder() {}
    }
}
```

Validation constraints such as `@NotNull`, `@NotBlank`, `@Size`, `@Pattern` and `@Email` can be declared directly on the rich type's attributes.

The `validate()` method must be called in the constructor, ensuring that an invalid instance cannot be constructed through that constructor.

```java
@Embeddable
public record Email(
    @NotBlank
    @jakarta.validation.constraints.Email
    String value
) implements SingleValue<String> {

    public Email {
        validate(value);
    }
}
```


If the validation is not done in the constructor, it can also be manually tested using the custom validator in the test:
```java
private final Validator validator = Validation.buildDefaultValidatorFactory().getValidator();
```

```java
var email = new Email("hannah@diefluchs.at");

Set<ConstraintViolation<Email>> violations = validator.validate(email);

assertTrue(violations.isEmpty());
```

Otherwise, `ConstraintViolationException` could be expected to test the automatic validation.

#### Cascaded Validation

Use `@Valid` to propagate Jakarta Validation to nested objects.

```java
@Embedded
@NotNull
@Valid
private Email email;

@ElementCollection
private List<@Valid Address> addresses;
```

- `@NotNull`: Validates that the reference is not null.
- `@Valid`: Validates the constraints within the referenced object.
- `validate()` in the constructor: Enforces constraints immediately upon instantiation.

Constructor validation and persistence-time validation are independent. Using both can result in repeated validation.

### Exceptions

Custom exception type with static instance methods for full points:
```java
public class DataConstraintViolationException extends RuntimeException {

  private DataConstraintViolationException(String message) {
    super(message);
  } 
  
  private DataConstraintViolationException(String message, Throwable cause) {
    super(message, cause);
  } 

  public static <T> DataConstraintViolationException forInvalidValue(Class<?> clazz, T value)  {
    return new DataConstraintViolationException("Invalid value provided for: %s, provided value: %s.".formatted(clazz.getSimpleName(), value.toString()));
  }
  
  public static <T> DataConstraintViolationException forMissingValue(Class<?> clazz) {
    return new DataConstraintViolationException("Missing value for: %s".formatted(clazz.getSimpleName()));
  }
  
  public static <E extends Enum<E>> DataConstraintViolationException forInvalidEnumVariant(Class<E> clazz) {
    return new DataConstraintViolationException("Expected valid enum variant for: %s".formatted(clazz.getSimpleName()));
  }
  
  public static <T> DataConstraintViolationException forInvalidTimePeriod(Class<?> clazz, T start, T end) {
    return new DataConstraintViolationException("Invalid time period for %s, with start: %s and end: %s.".formatted(clazz.getSimpleName(), start.toString(), end.toString()));
  }
}
```

## Persistence

### Repository
Responsible for persisting entities to the database. This is where queries are defined as well. Often times, it is more efficient to use the generated queries, such as:
- findBy
- countBy
- existsBy
- delteBy
- ...

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface CustomerRepository extends JpaRepository<Customer, Customer.CustomerId> {
  public Optional<Customer> findByFirstnameAndLastname(String firstname, String lastname);
  
  // for more complex queries: (named parameters as :<name>)
  @Query("""
       SELECT c 
       FROM Customer c
       JOIN c.rentals r
       WHERE r.price > :price
       """)

	// for projections (where you select a specific field from the return value):
	@Query("""
		select new spengergasse.Projection(s.firstname, s.grade)
		from Student s
		""")
		public Projection projectionFromStudent()
	}
```

### Lists
The return value of queries targeting collections can be a any generic list, such as List/Set/Slice/Page:

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface CustomerRepository extends JpaRepository<Customer, Customer.CustomerId> {
  
  public Slice<Customer> findCustomersWithRentalsAbove(BigDecimal price);

}
````

### Projections
Used to select specific fields as the return-values of queries.

```java
package spengergasse;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

public record Projection(String firstname, int grade) {}

@Repository
public interface CustomerRepository extends JpaRepository<Customer, Customer.CustomerId> {
  Optional<T> findByXXXProjected(XXX, T.class);
}
```


### Entity
Needs `@Entity` and `@Id` or `@EmbeddedId`; `@Table` is optional but recommended.
Technical attributes like id are most likely not represented in the UML class diagram!

```java
@Entity
@Table(name="users")
public class User {
	private @EmbeddedId UserId id;

	private String firstName;

	@NotNull private String lastName;
	private record UserId(@GeneratedValue Long id) implements Serializable {}
}
```

Important Annotations:
- `@NoArgsConstructor(access = AccessLevel.PROTECTED)` ... for JPA
- `@AllArgsConstructor`
- `@Builder` or `@SuperBuilder` for inhertance-entities
- `@Getter`
- `@Setter`
- `@EqualsAndHashcode(of = "id")`

### Value Objects
Must **not** define an @Id or @EmbeddedId.

```java
@Embeddable
public record Address() {}
```

If one type of value object occurs in an owner-entity multiple times, the attributes and associations must be overriden, to prevent duplicate columns:

```java
/** An Entity to which the Embeddable has a ManyToOne relation */
@Entity
public class Location {
  @Id
  private java.lang.Integer id; 

  ...
}

/** Embeddable that will be embed twice in the same table */
@Embeddable 
public class User {
  // Basic mapping
  @Column(name="USER_NAME")
  private java.lang.String userName;

  // Basic mapping
  @Column(name="USER_ACCOUNT")
  private java.lang.Integer userAccount;

  // Relationship
  @ManyToOne()
  @JoinColumn(name = "LOCATION_ID", referencedColumnName = "id")
  public Location location;

  ...
}

/** Entity holding two instances of the same Embeddable type */
@Entity
public class Employee {
  @Id
  private long id;
  ...
  
  // Embed an instance of User
  @Embedded
  // rename the basic mappings
  @AttributeOverrides({
    @AttributeOverride(name="userName", column=@Column(name="EMPLOYEE_NAME")),
    @AttributeOverride(name="userAccount", column=@Column(name="EMPLOYEE_ACCOUNT"))
  })
  // rename the relationship
  @AssociationOverrides({
    @AssociationOverride(name = "location",
                joinColumns = @JoinColumn(name = "EMPLOYEE_LOCATION_ID"))
  })
  private User employee;

  // Embed a second instance of User
  @Embedded
  // rename the basic mappings
  @AttributeOverrides({
    @AttributeOverride(name="userName", column=@Column(name="SUPERVISOR_NAME")),
    @AttributeOverride(name="userAccount", column=@Column(name="SUPERVISOR_ACCOUNT"))
  })
  // rename the relationship
  @AssociationOverrides({
    @AssociationOverride(name = "location",
                joinColumns = @JoinColumn(name = "SUPERVISOR_LOCATION_ID"))
  })
  private User supervisor;

  ...
}
```

#### New embedding of multiple embeddables

There is a new Hibernate feature as an alternative to `AttributeOverrides`:

```java
import org.hibernate.annotations.EmbeddedColumnNaming;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Embedded;


@Entity
public class Person {

  /// ...
  @Embedded
  @EmbeddedColumnNaming("home_%s")
  private Address homeAddress;

  @Embedded
  @EmbeddedColumnNaming("work_%s")
  private Address workAddress;

}
```

Note that this feature does not work for associations.

### Rich Types
Represents a type, that should be mapped to a single database column. Implemented via @Embeddable or by providing a @Converter / implements AttributeConverter.

```java
@Embeddable
public record Email(@Email String address) {}

public record GeoCoordinate(double longitude, double latitude) {}

@Converter(autoapply=true)
public GeoCoordinateConverter implements AttributeConverter<GeoCoordinate, String> {
...
}

```

Converters **MUST NOT** check for business logic/null. This is the responsibility of the rich-type constructor. In case of null as an input, null is returned.
### Enumerations
Faulty default behavior when mapped, we use a converter to ensure consistency.
```java
public enum GamePlatform {
  PC,
  PLAYSTATION,
  XBOX,
  SWITCH
}
```

```java
package at.spengergasse.ivehif.december_probetest.persistance.converters;

import at.spengergasse.ivehif.december_probetest.foundation.DataConstraintViolationException;
import at.spengergasse.ivehif.december_probetest.richtypes.GamePlatform;
import jakarta.persistence.AttributeConverter;
import jakarta.persistence.Converter;

@Converter(autoApply = true)
public class GamePlatformConverter implements AttributeConverter<GamePlatform, Character>{

	@Override
	public Character convertToDatabaseColumn(GamePlatform value) {
	  return switch(value) {
	    case null -> null;
	    case GamePlatform.PC -> 'P';
	    case GamePlatform.PLAYSTATION -> 'Y';
	    case GamePlatform.XBOX -> 'X';
	    case GamePlatform.SWITCH -> 'S';
	  };
	}

	@Override
	public GamePlatform convertToEntityAttribute(Character dbData) {
	  return switch(dbData) {
	    case null -> null;
	    case 'P' -> GamePlatform.PC;
	    case 'Y' -> GamePlatform.PLAYSTATION;
	    case 'X' -> GamePlatform.XBOX;
	    case 'S' -> GamePlatform.SWITCH;
	    default -> throw DataConstraintViolationException.forInvalidEnumVariant(GamePlatform.class);
	  };
	}
}
```
### Basic Attributes
If you have a special name that might be reserved, overwrite it with `@Column(name = "...")`

### Inheritance
#### Single-Table
Single table inheritance is the simplest and typically the best performing and best solution. It is like a roll-up in database design – all child-table fields are put into the parent-entity. There is just one actual table in the database.

```java
@Entity
@Inheritance
@DiscriminatorColumn(name="PROJ_TYPE") // column used to differentiate
@Table(name="PROJECT")
public  class Project implements Serializable{
  @EmbeddedId
  private ProjectId id;
  ...
}

@Entity
@DiscriminatorValue("L")
public class LargeProject extends Project {
  private BigDecimal budget;
}

@Entity
@DiscriminatorValue("S")
public class SmallProject extends Project {
}
```

Result:

| ID  | PROJ_TYPE | NAME        | BUDGET |
| --- | --------- | ----------- | ------ |
| 1   | L         | Accountings | 5000   |
| 2   | S         | Legal       | null   |

#### Joined

Joined inheritance is the most logical inheritance solution because it mirrors the object model in the data model. In joined inheritance a table is defined for _each_ class in the inheritance hierarchy to store _only_ the local attributes of that class. The child-tables ID column is a FK to the parent. Note the `@PrimaryKeyJoinColumn(foreignKey = ...)` annotation.
```java
@Entity
@Table(name="media")
@Inheritance(strategy = InheritanceType.JOINED)
public class Medium {
  private @EmbeddedId MediumId id;
  private @NotNull String title;
  private @Min(1888) Integer releaseYear;
  private String genre;
  private @Version Integer version;

  public record MediumId(@GeneratedValue Long id) implements Serializable {}
  
}

@Table(name="movies")
@PrimaryKeyJoinColumn(foreignKey = @ForeignKey(name = "FK_movie_media")) // for joined inheritance
public class Movie extends Medium {
  private String director;
  private Integer durationInMinutes;
  private AgeRating ageRating; // converted auto-applied
}
```

#### Table-Per-Class
Table per class inheritance allows inheritance to be used in the object model, when it does not exist in the data model. Nevertheless, the parent-class CAN still exist as an entity (if non-abstract). In table per class inheritance a table is defined for _each_ concrete class in the inheritance hierarchy to store _all_ the attributes of that class and _all_ of its superclasses.
```java
@Entity
@Inheritance(strategy=InheritanceType.TABLE_PER_CLASS)
public abstract class Project {
  @Id
  private long id;
  ...
}
@Entity
@Table(name="LARGEPROJECT")
public class LargeProject extends Project {
  private BigDecimal budget;
}
@Entity
@Table(name="SMALLPROJECT")
public class SmallProject extends Project {
}
```
Result:
SMALLPROJECT:

| ID  | NAME  |
| --- | ----- |
| 2   | Legal |

LARGEPROJECT:

| ID  | NAME       | BUDGET |
| --- | ---------- | ------ |
| 1   | Accounting | 5000   |

#### Mapped Superclass
Mapped superclass inheritance also allows inheritance to be used in the object model, when it does not exist in the data model. It is similar to table per class inheritance, but does not allow querying, persisting, or relationships to the superclass. This is like a roll-down.
```java
@MappedSuperclass
public abstract class Project {
  @EmbeddedId
  private ProjectId id;
  @Column(name="NAME")
  private String name;
  ...
}
// shared columns wowww that can be changed hoooh
@Entity
@Table(name="LARGEPROJECT")
@AttributeOverride(name="NAME", column=@Column(name="PROJECT_NAME"))
public class LargeProject extends Project {
  private BigDecimal budget;
  ...
}
```
I don't see why you would ever make use to this for our use-case.

#### Value Objects
Supported since Hibernate 6.6. Works similarly to single-table inheritance, but without `@Inheritance` or an ID. The parent class can be abstract or concrete.

```java
@Embeddable
@DiscriminatorColumn(name = "contact_type")
public abstract class Contact {
    private String name;
}

@Embeddable
@DiscriminatorValue("EMAIL")
public class EmailContact extends Contact {
    private String email;
}

@Embeddable
@DiscriminatorValue("PHONE")
public class PhoneContact extends Contact {
    private String phoneNumber;
}
```

When embedded, the owner table contains the attributes of all subclasses and a discriminator column. Subclass-specific columns must generally be nullable.

When used in an `@ElementCollection`, all subclasses are stored in the same collection table.

### ForeignKeys
Mind the necessary configuration of CascadeType s and the optional, but recommended config of the physical @JoinColumn (FK-Constraint). `@ForeignKey(name = "FK_a_b")`

#### Cascade Types

- `PERSIST`: Propagates persistence to referenced entities.
- `MERGE`: Propagates merging to referenced entities.
- `REMOVE`: Propagates deletion to referenced entities.
- `ALL`: Includes all cascade operations.
- `orphanRemoval = true`: Deletes a child when it is removed from the relationship.

For composition, typically use `PERSIST`, `MERGE` and `REMOVE`, as well as `orphanRemoval = true` on the inverse side (`@OneToMany`: holds the collection).

Cascading is independent of relationship ownership.

### Collections

#### of Entities
Usually mapped via reverse foreign key or an intermediate table. Mind the declaration of necessary foreign key constraints. Overall, a relationship is always uni-direction, to map the other side, the `mappedBy` attribute must be used.

Note that the `owning side` of a relationship is not the owning side in the domain-logic sense. In JPA, it is just the side that is responsible for managing the relation via FK.

Overview of annotations:
```
- bidirectional:
  - @OneToOne: mappedBy (required on inverse side), @JoinColumn (optional on owning side)
  - @OneToMany (=inverse side): mappedBy (required)
  - @ManyToOne (=owning side): @JoinColumn (optional)
- unidirectional:
  - @OneToOne: @JoinColumn (optional, would be on owning side -> but no JoinTable is created by default)
  - @OneToMany: @JoinColumn (required, otherwise a JoinTable is created -> specifies field in the referenced table!)
  - @ManyToOne: @JoinColumn (optional -> but no JoinTable is created by default)
```

##### OneToOne
```java
@Entity
public class Employee {
	@EmbeddedId
	private EmplyoeeId id;
	...

  // owning side of relationship
	@OneToOne(fetch=FetchType.LAZY) // or eager is fetched a lot
	@JoinColumn(foreignKey = @ForeignKey(name = "ermwatthesigma" )) // nullable = true/false
	private Address address;
  
}

@Entity
public class Address {
	@EmbeddedId
	private AddressId id;
	...

  // inverse side of relationship
	@OneToOne(fetch=FetchType.LAZY, mappedBy="address")
	private Employee owner;
	...
}
```
##### OneToMany

```java
@Entity
@Table(name="rentals")
public class Rental {
	public record RentalId(@GeneratedValue Long id) implements Serializable {}
	private @EmbeddedId RentalId id;
	...

  // owning side of relationship
	@ManyToOne(cascade = { CascadeType.PERSIST, CascadeType.MERGE })
	@JoinColumn(nullable = false, foreignKey = @ForeignKey(name = "FK_rental_customer")) // JoinColumn not actually necessary, but we want to rename the FK here; for uni-directional relationships OneToMany mapings will use a JoinTable by default!
	private @NotNull Customer customer;
	...
}

@Entity
@Table(name="customers")
public class Customer {
	private @EmbeddedId CustomerId id;
	...

  // inverse side of relationship
	@OneToMany(mappedBy = "customer", cascade = { CascadeType.PERSIST, CascadeType.MERGE })
	private List<Rental> rentals;

```
##### ManyToMany

There is no differentiation between the two sides, either one can contain the `@JoinTable` annotation.

```java
@Entity
@Table(name="affiliations")
public class Affiliation {
    @Builder.Default // default value of builder: new HashSet<>(3); otherwise will be null
    @ManyToMany(cascade = CascadeType.PERSIST)
    @JoinTable( // "Kreuztabelle"
        name = "affiliation_countries",
        joinColumns = @JoinColumn(
            name = "affiliation_id",
            foreignKey = @ForeignKey(name = "FK_affiliation_countries_2_affiliation")
        ),
        inverseJoinColumns = @JoinColumn(
            name = "country_id",
            foreignKey = @ForeignKey(name = "FK_affiliation_countries_2_country")
        )
    )
    private List<Country> countries = new ArrayList<>(3);
    ...
}

@Entity
@Table(name="countries")
public class Country {
	@Builder.Default
    @ManyToMany(mappedBy = "countries") // other side of relationship
    private List<Affiliation> affiliations = new ArrayList<>(20);
	...
}
```

##### Recursive Relationships

An entity can reference other instances of its own type.

```java
@Entity
public class Comment {
    @EmbeddedId
    private CommentId id;

    @ManyToOne(
        fetch = FetchType.LAZY,
        cascade = {CascadeType.PERSIST, CascadeType.MERGE}
    )
    @JoinColumn(
        name = "parent_id",
        foreignKey = @ForeignKey(name = "FK_comment_parent")
    )
    private Comment parent;

    @OneToMany(
        mappedBy = "parent",
        fetch = FetchType.LAZY,
        cascade = {
            CascadeType.PERSIST,
            CascadeType.MERGE,
            CascadeType.REMOVE
        }
    )
    private List<@Valid Comment> subcomments = new ArrayList<>();
}
```

- The parent must be nullable to allow root comments.
- Deleting a parent deletes its subcomments recursively.
- Do not cascade REMOVE towards the parent. (!)
- Both sides of the relationship must be kept consistent manually.

#### of ValueObjects
Because valueobjects do not have an ID, we create an extra table for the collection with a FK to the owner of the value object.
```java
    @Builder.Default
    @ElementCollection
    @CollectionTable(
        name = "challenge_attachements",
        foreignKey = @ForeignKey(name = "FK_challenge_attachements_2_challenge")
    )
    private List<ChallengeAttachment> attachements = new ArrayList<>(3);
```

By default, the name of the collection table will be `<name of parent entity>_<name of value object>s`. The column referencing the parent entity (`JoinColumn`) will have the name `<name of parent entity>_id` by default. This can be changed by specifying the `joinColumns` variable in the `@CollectionTable` annotation.

##### bi-directional example

```java
@Entity
class Photo {
    private @Id @GeneratedValue Long id;
    @ElementCollection
    @CollectionTable(foreignKey = @ForeignKey(
            name = "FK_photo_comments_2_photo"))
    @OrderColumn // adds a seperate column that keeps track of the order of the list
    private List<@Valid Comment> comments = new ArrayList<>();
}
@Embeddable
record Comment(
        @NotNull
        @Column(nullable = false)
        LocalDateTime creationTs,
        @NotNull
        @ManyToOne(cascade = {CascadeType.PERSIST, CascadeType.MERGE},
                optional = false)
        @JoinColumn(nullable = false, foreignKey = @ForeignKey(
                name = "FK_photo_comments_2_users"))
        User user,
        @NotNull @Valid
        @Column(length = CommentText.MAX_LENGTH, nullable = false)
        CommentText text) {}
```

Will generate the DDL schema:

```sql
create table photo (
    id bigint not null,
    primary key (id)
);
create table photo_comments (
    comments_order integer not null check ((comments_order>=0)),
    creation_ts timestamp(6) not null,
    photo_id bigint not null,
    user_id bigint not null,
    text varchar(4096) not null,
    primary key (comments_order, photo_id)
);
create table users (
    id bigint not null,
    primary key (id)
);
alter table if exists photo_comments
   add constraint FK_photo_comments_2_users
   foreign key (user_id)
   references users;
alter table if exists photo_comments
   add constraint FK_photo_comments_2_photo
   foreign key (photo_id)
   references photo;
```

## Optimistic Locking
Every entity that also has a repository and where it generally makes sense (does not just inherit all attributes from parent etc.) must have a version field for optimistic locking.
```java
private @Version Integer version;
```

## JPQL

The `@Query` annotation can be used to build more complex queries inside repositories.

Queries use entity names and Java attributes, not database tables or columns

```java
@Query("select e from Employee e where e.salary > :minimum")
List<Employee> findAboveSalary(@Param("minimum") BigDecimal minimum);
```

### Joins

- join: only matching entries.
- left join: retain entries without a match.
- join fetch: also load the association.
- distinct: remove duplicate results.

```sql
select distinct e
from Employee e
join e.projects p
where p.name = :name
```

### Projections

Constructor projections require the fully qualified class name and matching argument types.

```java
public record DepartmentStats(String name, Long count) {}
```

```sql
select new com.example.DepartmentStats(d.name, count(e))
from Department d
left join d.employees e
group by d.id, d.name
having count(e) >= :minimum
order by count(e) desc
```

### Aggregates

| Function | Result |
|---|---|
| `count(...)` | `Long` |
| `avg(...)` | `Double` |
| `sum(...)` | Depends on numeric type |
| `min(...)`, `max(...)` | Attribute type |

### Useful expressions

```sql
e.name like :pattern
e.salary between :minimum and :maximum
e.department is null
e.status in :statuses
e.projects is empty
size(e.projects) > :minimum
:project member of e.projects
```

### Subqueries

```sql
select d from Department d
where exists (
    select e from Employee e
    where e.department = d and e.salary > :minimum
)
```

### Inheritance

```sql
select p from Person p                   -- includes subtypes
select p from Person p where type(p) = Employee
```
