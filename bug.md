\AppData\Local\Temp\cp_834r1l26qe8nmp6jsaq46ckph.argfile' 'com.example.billingservice.BillingserviceApplication'             .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.3.0)

2024-06-13T19:39:06.496+08:00  INFO 13864 --- [billingservice] [  restartedMain] c.e.b.BillingserviceApplication          :
 Starting BillingserviceApplication using Java 17.0.10 with PID 13864 (C:\Users\ohchi\OneDrive\Desktop\学校\205\billingservice\target\classes started by ohchi in C:\Users\ohchi\OneDrive\Desktop\学校\205\billingservice)                            2024-06-13T19:39:06.499+08:00  INFO 13864 --- [billingservice] [  restartedMain] c.e.b.BillingserviceApplication          :
 No active profile set, falling back to 1 default profile: "default"                                                       2024-06-13T19:39:06.545+08:00  INFO 13864 --- [billingservice] [  restartedMain] .e.DevToolsPropertyDefaultsPostProcessor :
 Devtools property defaults active! Set 'spring.devtools.add-properties' to 'false' to disable                             2024-06-13T19:39:06.545+08:00  INFO 13864 --- [billingservice] [  restartedMain] .e.DevToolsPropertyDefaultsPostProcessor :
 For additional web related logging consider setting the 'logging.level.web' property to 'DEBUG'                           2024-06-13T19:39:07.369+08:00  INFO 13864 --- [billingservice] [  restartedMain] .s.d.r.c.RepositoryConfigurationDelegate :
 Bootstrapping Spring Data JPA repositories in DEFAULT mode.                                                               2024-06-13T19:39:07.418+08:00  INFO 13864 --- [billingservice] [  restartedMain] .s.d.r.c.RepositoryConfigurationDelegate :
 Finished Spring Data repository scanning in 40 ms. Found 1 JPA repository interface.                                      2024-06-13T19:39:08.136+08:00  INFO 13864 --- [billingservice] [  restartedMain] o.s.b.w.embedded.tomcat.TomcatWebServer  :
 Tomcat initialized with port 8080 (http)                                                                                  2024-06-13T19:39:08.150+08:00  INFO 13864 --- [billingservice] [  restartedMain] o.apache.catalina.core.StandardService   :
 Starting service [Tomcat]                                                                                                 2024-06-13T19:39:08.151+08:00  INFO 13864 --- [billingservice] [  restartedMain] o.apache.catalina.core.StandardEngine    :
 Starting Servlet engine: [Apache Tomcat/10.1.24]                                                                          2024-06-13T19:39:08.206+08:00  INFO 13864 --- [billingservice] [  restartedMain] o.a.c.c.C.[Tomcat].[localhost].[/]       :
 Initializing Spring embedded WebApplicationContext                                                                        2024-06-13T19:39:08.206+08:00  INFO 13864 --- [billingservice] [  restartedMain] w.s.c.ServletWebServerApplicationContext :
 Root WebApplicationContext: initialization completed in 1660 ms                                                           2024-06-13T19:39:08.642+08:00  INFO 13864 --- [billingservice] [  restartedMain] o.hibernate.jpa.internal.util.LogHelper  :
 HHH000204: Processing PersistenceUnitInfo [name: default]                                                                 2024-06-13T19:39:08.757+08:00  INFO 13864 --- [billingservice] [  restartedMain] org.hibernate.Version                    :
 HHH000412: Hibernate ORM core version 6.5.2.Final                                                                         2024-06-13T19:39:08.828+08:00  INFO 13864 --- [billingservice] [  restartedMain] o.h.c.internal.RegionFactoryInitiator    :
 HHH000026: Second-level cache disabled                                                                                    2024-06-13T19:39:08.840+08:00 ERROR 13864 --- [billingservice] [  restartedMain] j.LocalContainerEntityManagerFactoryBean :
 Failed to initialize JPA EntityManagerFactory: Unable to resolve name [org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy] as strategy [org.hibernate.boot.model.naming.PhysicalNamingStrategy]                                 2024-06-13T19:39:08.842+08:00  WARN 13864 --- [billingservice] [  restartedMain] ConfigServletWebServerApplicationContext :
 Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'entityManagerFactory' defined in class path resource [org/springframework/boot/autoconfigure/orm/jpa/HibernateJpaConfiguration.class]: Unable to resolve name [org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy] as strategy [org.hibernate.boot.model.naming.PhysicalNamingStrategy]                     2024-06-13T19:39:08.848+08:00  INFO 13864 --- [billingservice] [  restartedMain] o.apache.catalina.core.StandardService   :
 Stopping service [Tomcat]                                                                                                 2024-06-13T19:39:08.876+08:00  INFO 13864 --- [billingservice] [  restartedMain] .s.b.a.l.ConditionEvaluationReportLogger :


Error starting ApplicationContext. To display the condition evaluation report re-run your application with 'debug' enabled.
2024-06-13T19:39:08.910+08:00 ERROR 13864 --- [billingservice] [  restartedMain] o.s.boot.SpringApplication               :
 Application run failed                                                                                                    
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'entityManagerFactory' defined in cl
ass path resource [org/springframework/boot/autoconfigure/orm/jpa/HibernateJpaConfiguration.class]: Unable to resolve name [org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy] as strategy [org.hibernate.boot.model.naming.PhysicalNamingStrategy]                                                                                                                at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapa
bleBeanFactory.java:1788) ~[spring-beans-6.1.8.jar:6.1.8]                                                                          at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapabl
eBeanFactory.java:600) ~[spring-beans-6.1.8.jar:6.1.8]                                                                             at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableB
eanFactory.java:522) ~[spring-beans-6.1.8.jar:6.1.8]                                                                               at org.springframework.beans.factory.support.AbstractBeanFactory.lambda$doGetBean$0(AbstractBeanFactory.java:337) ~
[spring-beans-6.1.8.jar:6.1.8]                                                                                                     at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry
.java:234) ~[spring-beans-6.1.8.jar:6.1.8]                                                                                         at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:335) ~[spring-b
eans-6.1.8.jar:6.1.8]                                                                                                              at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:205) ~[spring-bea
ns-6.1.8.jar:6.1.8]                                                                                                                at org.springframework.context.support.AbstractApplicationContext.finishBeanFactoryInitialization(AbstractApplicati
onContext.java:952) ~[spring-context-6.1.8.jar:6.1.8]                                                                              at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:624) ~[sp
ring-context-6.1.8.jar:6.1.8]                                                                                                      at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.refresh(ServletWebServerApplicat
ionContext.java:146) ~[spring-boot-3.3.0.jar:3.3.0]                                                                                at org.springframework.boot.SpringApplication.refresh(SpringApplication.java:754) ~[spring-boot-3.3.0.jar:3.3.0]   
        at org.springframework.boot.SpringApplication.refreshContext(SpringApplication.java:456) ~[spring-boot-3.3.0.jar:3.
3.0]                                                                                                                               at org.springframework.boot.SpringApplication.run(SpringApplication.java:335) ~[spring-boot-3.3.0.jar:3.3.0]       
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:1363) ~[spring-boot-3.3.0.jar:3.3.0]      
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:1352) ~[spring-boot-3.3.0.jar:3.3.0]      
        at com.example.billingservice.BillingserviceApplication.main(BillingserviceApplication.java:10) ~[classes/:na]     
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[na:na]
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77) ~[na:na]       
        at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[na:na
]                                                                                                                                  at java.base/java.lang.reflect.Method.invoke(Method.java:568) ~[na:na]
        at org.springframework.boot.devtools.restart.RestartLauncher.run(RestartLauncher.java:50) ~[spring-boot-devtools-3.
3.0.jar:3.3.0]                                                                                                             Caused by: org.hibernate.boot.registry.selector.spi.StrategySelectionException: Unable to resolve name [org.springframework
.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy] as strategy [org.hibernate.boot.model.naming.PhysicalNamingStrategy]         at org.hibernate.boot.registry.selector.internal.StrategySelectorImpl.selectStrategyImplementor(StrategySelectorImp
l.java:154) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                          at org.hibernate.boot.registry.selector.internal.StrategySelectorImpl.resolveStrategy(StrategySelectorImpl.java:236
) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                    at org.hibernate.boot.registry.selector.internal.StrategySelectorImpl.resolveDefaultableStrategy(StrategySelectorIm
pl.java:180) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                         at org.hibernate.boot.registry.selector.internal.StrategySelectorImpl.resolveDefaultableStrategy(StrategySelectorIm
pl.java:167) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                         at org.hibernate.boot.internal.MetadataBuilderImpl$MetadataBuildingOptionsImpl.<init>(MetadataBuilderImpl.java:737)
 ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                     at org.hibernate.boot.internal.MetadataBuilderImpl.<init>(MetadataBuilderImpl.java:139) ~[hibernate-core-6.5.2.Fina
l.jar:6.5.2.Final]                                                                                                                 at org.hibernate.boot.MetadataSources.getMetadataBuilder(MetadataSources.java:164) ~[hibernate-core-6.5.2.Final.jar
:6.5.2.Final]                                                                                                                      at org.hibernate.jpa.boot.internal.EntityManagerFactoryBuilderImpl.<init>(EntityManagerFactoryBuilderImpl.java:276)
 ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                     at org.hibernate.jpa.boot.internal.EntityManagerFactoryBuilderImpl.<init>(EntityManagerFactoryBuilderImpl.java:197)
 ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                     at org.springframework.orm.jpa.vendor.SpringHibernateJpaPersistenceProvider.createContainerEntityManagerFactory(Spr
ingHibernateJpaPersistenceProvider.java:63) ~[spring-orm-6.1.8.jar:6.1.8]                                                          at org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean.createNativeEntityManagerFactory(LocalContain
erEntityManagerFactoryBean.java:390) ~[spring-orm-6.1.8.jar:6.1.8]                                                                 at org.springframework.orm.jpa.AbstractEntityManagerFactoryBean.buildNativeEntityManagerFactory(AbstractEntityManag
erFactoryBean.java:409) ~[spring-orm-6.1.8.jar:6.1.8]                                                                              at org.springframework.orm.jpa.AbstractEntityManagerFactoryBean.afterPropertiesSet(AbstractEntityManagerFactoryBean
.java:396) ~[spring-orm-6.1.8.jar:6.1.8]                                                                                           at org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean.afterPropertiesSet(LocalContainerEntityManage
rFactoryBean.java:366) ~[spring-orm-6.1.8.jar:6.1.8]                                                                               at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.invokeInitMethods(AbstractAutowireC
apableBeanFactory.java:1835) ~[spring-beans-6.1.8.jar:6.1.8]                                                                       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapa
bleBeanFactory.java:1784) ~[spring-beans-6.1.8.jar:6.1.8]                                                                          ... 20 common frames omitted
Caused by: org.hibernate.boot.registry.classloading.spi.ClassLoadingException: Unable to load class [org.springframework.bo
ot.orm.jpa.hibernate.SpringPhysicalNamingStrategy]                                                                                 at org.hibernate.boot.registry.classloading.internal.ClassLoaderServiceImpl.classForName(ClassLoaderServiceImpl.jav
a:126) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                               at org.hibernate.boot.registry.selector.internal.StrategySelectorImpl.selectStrategyImplementor(StrategySelectorImp
l.java:150) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                          ... 35 common frames omitted
Caused by: java.lang.ClassNotFoundException: Could not load requested class : org.springframework.boot.orm.jpa.hibernate.Sp
ringPhysicalNamingStrategy                                                                                                         at org.hibernate.boot.registry.classloading.internal.AggregatedClassLoader.findClass(AggregatedClassLoader.java:216
) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                    at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:587) ~[na:na]
        at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
        at java.base/java.lang.Class.forName0(Native Method) ~[na:na]
        at java.base/java.lang.Class.forName(Class.java:467) ~[na:na]
        at org.hibernate.boot.registry.classloading.internal.ClassLoaderServiceImpl.classForName(ClassLoaderServiceImpl.jav
a:123) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                               ... 36 common frames omitted
Caused by: java.lang.Throwable: null
        at org.hibernate.boot.registry.classloading.internal.AggregatedClassLoader.findClass(AggregatedClassLoader.java:209
) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                    ... 41 common frames omitted
        Suppressed: java.lang.ClassNotFoundException: org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrate
gy                                                                                                                                         at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641) ~[na:na]        
                at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188) ~[na:na]     
                at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
                at java.base/java.lang.Class.forName0(Native Method) ~[na:na]
                at java.base/java.lang.Class.forName(Class.java:467) ~[na:na]
                at org.springframework.boot.devtools.restart.classloader.RestartClassLoader.loadClass(RestartClassLoader.ja
va:121) ~[spring-boot-devtools-3.3.0.jar:3.3.0]                                                                                            at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
                at org.hibernate.boot.registry.classloading.internal.AggregatedClassLoader.findClass(AggregatedClassLoader.
java:206) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                    ... 41 common frames omitted
        Suppressed: java.lang.ClassNotFoundException: org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrate
gy                                                                                                                                         at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641) ~[na:na]        
                at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188) ~[na:na]     
                at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
                at org.hibernate.boot.registry.classloading.internal.AggregatedClassLoader.findClass(AggregatedClassLoader.
java:206) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                    ... 41 common frames omitted
        Suppressed: java.lang.ClassNotFoundException: org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrate
gy                                                                                                                                         at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641) ~[na:na]        
                at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188) ~[na:na]     
                at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
                at java.base/java.lang.Class.forName0(Native Method) ~[na:na]
                at java.base/java.lang.Class.forName(Class.java:467) ~[na:na]
                at org.springframework.boot.devtools.restart.classloader.RestartClassLoader.loadClass(RestartClassLoader.ja
va:121) ~[spring-boot-devtools-3.3.0.jar:3.3.0]                                                                                            at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
                at org.hibernate.boot.registry.classloading.internal.AggregatedClassLoader.findClass(AggregatedClassLoader.
java:206) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                    ... 41 common frames omitted
        Suppressed: java.lang.ClassNotFoundException: org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrate
gy                                                                                                                                         at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641) ~[na:na]        
                at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188) ~[na:na]     
                at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
                at org.hibernate.boot.registry.classloading.internal.AggregatedClassLoader.findClass(AggregatedClassLoader.
java:206) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]                                                                                    ... 41 common frames omitted

