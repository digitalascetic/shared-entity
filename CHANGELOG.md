# CHANGELOG

7.2.0
-----
* Requires PHP ^8.4 and conflicts with `doctrine/orm` <3.4 and `doctrine/doctrine-bundle` <3.0: entities are native lazy objects, there are no proxy classes any more. Doctrine ORM 2 is no longer supported.
* Removed every use of `Doctrine\Common\Util\ClassUtils` in favour of `::class`; `doctrine/common` is no longer needed and has been dropped from `require`.

7.1.0
-----
* `BaseSharedEntity` is a mapped superclass: Doctrine ORM 3 requires every mapped field to be declared by a mapped class.

7.0.0
-----
* Requires Symfony ^7.4 and PHP ^8.2.
* `SharedEntityDenormalizer` implements `getSupportedTypes()` and declares return types.
* `SharedEntityDoctrineSubscriber` is registered as a Doctrine event listener instead of a subscriber.
* Added the native return types required by Symfony 7 (configuration, commands, extension, event subscribers).
* Serializer and routing attributes are imported from their `Attribute` namespaces.

6.2.10
-----
* Avoid using cache for SharedEntityDenormalizer.
* Avoid constructor missing arguments exception at deserializing object with only Source field.

6.2.9
-----
* Higher prirority for SharedEntityDenormalizer.
* Instantiate object if not exists.

6.2.8
-----
* (SharedEntitySubscriber) Replaced persist entity using EntityManager by a DQL update query.

6.2.7
-----
* SharedEntityDenormalizer default context.

6.2.6
-----
* Removed setConstructorArguments from SharedEntityDenormalizer

6.2.5
-----
* Avoid remove id from object.

6.2.4
-----
* Handle object at SharedEntityDenormalizer

6.2.3
-----
* Avoid error with ArrayDenormalizer

6.2.2
-----
* Fixed SharedEntityDenormalizer MissingConstructorArgumentsException

6.2.1
-----
* Fixed SharedEntityDenormalizer return denormalize data.

6.2.0
-----
* Symfony 6.2 compatibility.

3.0.0
-----
* Added DoctrineSharedEntityPass (CompilerPass) to decorate jms_serializer.object_constructor.
* Removed alias for jms_serializer.object_constructor.

2.0.1
------
* Fixed DoctrineSharedEntityConstructor $metadata->reflection is no longer available, instead we use \ReflectionClass

2.0.0
------
* Allow compatibility with JMS/Serializer to v.3.3.0
* Fixed DoctrineSharedEntityConstructor implementing ObjectConstructorInterface

1.0.12
------

 * Create ```SharedEntityTrait``` and tests.


1.0.11
------

 * **BUGFIX** Correctly handle deserializing non persisted entities with circular cross/circular references.


1.0.10
------

 * Added a static method to create ```Source``` object from source unique id.

1.0.9
------

 * **BUGFIX** Previous bugfix was not taking into consideration local/locally persisted entities: always use source id instead of deserialized id with ```SharedEntity```

1.0.8
-----

 * **BUGFIX** Always avoid deserializing remote id (id clash on updates). Also fixed error in regression test that allowed the bug to appear in the first place.

1.0.7
-----

 * **BUGFIX** Correctly handle non locally persisted remote ```SharedEntity``` (bug introduced in 1.0.6)
  

1.0.6
-----

 * Correctly handle serialized ```SharedEntity``` without source but with id (e.g. for client/server communication)
  

1.0.5
-----
 
 * Handle deserialization of "globally shared" ```SharedEntity``` represented by a ```null``` origin.
 * Added serialization group to ```Source``` properties to allow selective (de)serialization

1.0.4
-----

 * Handled case where an entity is shared without ```Source``` but with an id by throwing proper exception


1.0.1
-----

 * Feature: adding defuault id to ```BaseSharedEntity``` 
 * **Bugfix**: configuration parameter is ```origin``` and not ```default_origin```

1.0.0
-----

 * Initial release
