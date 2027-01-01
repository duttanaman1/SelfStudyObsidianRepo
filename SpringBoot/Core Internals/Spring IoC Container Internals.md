IoC Container → Core engine managing bean creation, wiring, lifecycle, and scope.

# Core Implementations

- `BeanFactory` → Basic container
- `ApplicationContext` → BeanFactory + enterprise features

Most used implementation:

- `DefaultListableBeanFactory`

# High-Level Flow (Startup)
```java
1. Load BeanDefinitions
2. Register BeanFactoryPostProcessors
3. Register BeanPostProcessors
4. Instantiate singleton beans
5. Apply post-processing (AOP, proxies)
6. Context ready
```

# 1️⃣ BeanDefinition Phase
BeanDefinition → Metadata describing a bean (class, scope, dependencies, init methods).

Sources:

- `@Component`
- `@Configuration`
- XML
- `@Bean`

Key classes:

- `BeanDefinition`
- `AnnotatedBeanDefinitionReader`
- `ClassPathBeanDefinitionScanner`

No objects created yet.

# 2️⃣ BeanFactoryPostProcessor Phase

Modifies BeanDefinitions before bean instantiation.

Example:

- `PropertySourcesPlaceholderConfigurer`
- `ConfigurationClassPostProcessor`

Important:
Runs before any bean is created.

# 3️⃣ BeanPostProcessor Registration

Interacts with actual bean instances.

Examples:

- `AutowiredAnnotationBeanPostProcessor`
- `AnnotationAwareAspectJAutoProxyCreator`

Enables:

- DI
- AOP
- [[@Transactional]]
- [[@Async]]

# 4️⃣ Bean Creation Internals

Main class:

- `AbstractAutowireCapableBeanFactory`

Bean creation steps:
```java
createBean()
  ↓
doCreateBean()
  ↓
createBeanInstance()
  ↓
populateBean()
  ↓
initializeBean()
```
# 5️⃣ 3-Level Singleton Cache (Very Important)

Used for circular dependency resolution.

Level 1 → `singletonObjects`
Fully initialized beans

Level 2 → `earlySingletonObjects`
Early exposed partially initialized beans

Level 3 → `singletonFactories`
ObjectFactory to create early reference (often proxy)

Flow:

- Bean A created
- Bean B needs A
- Early reference exposed from level 3
- Prevents infinite loop
Constructor injection bypasses this → circular dependency fails.
# 6️⃣ Dependency Resolution
Handled by:

- `DependencyDescriptor`
- `resolveDependency()`

Resolution order:
1. By type
2. @Primary
3. @Qualifier

# 7️⃣ Proxy Creation Point
Occurs in:

`postProcessAfterInitialization()`

If bean matches advisor:
- Wrap in proxy
- Replace original reference in singleton cache

# 8️⃣ Scopes Handling
Scopes managed by container:
- Singleton → one per container
- Prototype → new instance per request
- Web scopes → request, session

Scope logic inside `AbstractBeanFactory`.

# 9️⃣ Refresh() Method (ApplicationContext)
Core container bootstrap method.
Major steps:
```java
prepareRefresh()
obtainFreshBeanFactory()
invokeBeanFactoryPostProcessors()
registerBeanPostProcessors()
finishBeanFactoryInitialization()
finishRefresh()
```
# 🔟 Lifecycle Ownership
Container manages:
- Creation
- Injection
- Initialization
- Destruction (singleton only)

Prototype destruction not managed.
# Senior Interview Focus

- Difference between BeanDefinition and Bean instance
- 3-level cache purpose
- Where proxies are created
- When BeanFactoryPostProcessor runs
- How circular dependency is solved
- How refresh() orchestrates full startup
