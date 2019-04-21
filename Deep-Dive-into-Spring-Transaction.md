### Spring Transaction:

Comprehensive transaction support is among the most compelling reasons to use the Spring Framework. The Spring Framework provides a consistent abstraction for transaction management that delivers the following benefits:

Consistent programming model across different transaction APIs such as Java Transaction API (JTA), JDBC, Hibernate, Java Persistence API (JPA), and Java Data Objects (JDO).

Support for declarative transaction management.

Simpler API for programmatic transaction management than complex transaction APIs such as JTA.

Excellent integration with Spring's data access abstractions.

The following sections describe the Spring Framework's transaction value-adds and technologies. (The chapter also includes discussions of best practices, application server integration, and solutions to common problems.)

Advantages of the Spring Framework's transaction support model describes why you would use the Spring Framework's transaction abstraction instead of EJB Container-Managed Transactions (CMT) or choosing to drive local transactions through a proprietary API such as Hibernate.

Understanding the Spring Framework transaction abstraction outlines the core classes and describes how to configure and obtain DataSource instances from a variety of sources.

Synchronizing resources with transactions describes how the application code ensures that resources are created, reused, and cleaned up properly.

Declarative transaction management describes support for declarative transaction management.

Programmatic transaction management covers support for programmatic (that is, explicitly coded) transaction management.

## ACID :

### Atomicity − 

A transaction should be treated as a single unit of operation, which means either the entire sequence of operations is successful or unsuccessful.

###  Consistency − 

This represents the consistency of the referential integrity of the database, unique primary keys in tables, etc.

### Isolation − 

There may be many transaction processing with the same data set at the same time. Each transaction should be isolated from others to prevent data corruption.

### Durability − 

Once a transaction has completed, the results of this transaction have to be made permanent and cannot be erased from the database due to system failure.

Spring support two types of transaction management:
 > Programatic transaction management : 
   
Transaction management through code.

> Declarative transaction management : 
   
This means you separate transaction management from the business code. You only use annotations or XML-based configuration to manage the transactions


### Useful Links:
 1- [Tips for Debugging Spring's @Transactional Annotation](http://blog.timmattison.com/archives/2012/04/19/tips-for-debugging-springs-transactional-annotation/)

2- [how to use spring transaction in multithread](https://stackoverflow.com/questions/10407301/how-to-use-spring-transaction-in-multithread)


### Issue::
Exception in thread "main" org.hibernate.HibernateException: Could not obtain transaction-synchronized Session for current thread
	at org.springframework.orm.hibernate5.SpringSessionContext.currentSession(SpringSessionContext.java:143)
	at org.hibernate.internal.SessionFactoryImpl.getCurrentSession(SessionFactoryImpl.java:478)
	at co.in.sandi.dao.impl.UserDAOImpl.insertUser(UserDAOImpl.java:23)
	at co.in.sandi.tx.impl.UserManagerImpl.insertUser(UserManagerImpl.java:21)
	at co.in.sandi.boot.ApplicationInitializer.main(ApplicationInitializer.java:22)

Solu:
[stackoverflow](https://stackoverflow.com/questions/26203446/spring-hibernate-could-not-obtain-transaction-synchronized-session-for-current)


`You must enable the transaction support (<tx:annotation-driven> or @EnableTransactionManagement) and declare the transactionManager and it should work through the SessionFactory.`

`You must add @Transactional into your @Repository`

`With @Transactional in your @Repository Spring is able to apply transactional support into your repository.`

`Your Student class has no the @javax.persistence.* annotations how @Entity, I am assuming the Mapping Configuration for that class has been defined through XML.`

### Issue :
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'sessionFactory' defined in co.in.sandi.config.AppConfig: Invocation of init method failed; nested exception is java.lang.NoSuchMethodError: javax.persistence.Table.indexes()[Ljavax/persistence/Index;

Solu:
[stackoverflow](https://stackoverflow.com/questions/20734540/nosuchmethoderror-in-javax-persistence-table-indexesljavax-persistence-index)