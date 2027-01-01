Unique idea → Conditional auto-wiring engine that configures Spring beans based on classpath + missing beans.

What it is
Annotation from [[SpringBoot/Spring Boot]] that imports auto-configuration classes into ApplicationContext.

How it works internally

- Triggers `AutoConfigurationImportSelector`
- Reads `AutoConfiguration.imports` (Boot 3+)
- Loads config classes conditionally
- Applies `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`, `@ConditionalOnWebApplication`
- Registers only matching configurations

Core behavior

- Classpath driven → if dependency present, config activates
- Back-off mechanism → user-defined beans override auto-config
- Opinionated defaults → reduces manual configuration

Why we rarely use it directly
`@SpringBootApplication` already includes it

`@SpringBootApplication // = @Configuration + @EnableAutoConfiguration + @ComponentScan`

Example behavior
If `spring-boot-starter-data-jpa` present →

- Creates DataSource
- Configures EntityManager
- Sets up TransactionManager

Back-off example

`@Bean public DataSource dataSource() {     return new HikariDataSource(); }`

Boot won’t create its default DataSource because of `@ConditionalOnMissingBean`.

Excluding auto-config

`@SpringBootApplication(     exclude = DataSourceAutoConfiguration.class )`

When used

- Disable DB config in non-DB service
- Replace default config with custom implementation

Important interview points

- Not magic → pure conditional configuration
- Works before component scan finalization
- Ordered via `AutoConfiguration` metadata
- Debug with `--debug` to see condition evaluation report

2-minute summary
@EnableAutoConfiguration = Smart conditional configuration loader that activates beans based on environment and backs off when user overrides.
