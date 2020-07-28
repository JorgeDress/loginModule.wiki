# 1. Get started

Login Module is designed to be easily integrated in any maven (or not) java program. There are two ways of doing it:

## 1.1. The easy way: maven dependencies

First, you will need to write this in the `dependencies` of your `pom.xml`:

```xml
<dependencies>
     <dependency>
          <groupId>com.jorgedress.loginModule</groupId>
          <artifactId>loginmodule</artifactId>
          <version>1.2.0-RELEASE</version>
     </dependency>
</dependencies>
```

And then install:

```bash
mvn install
```

That's it, now you have Login Module in your software. Go to [methods](https://github.com/JorgeDress/loginModule/wiki/Get-Started#methods) for further information of how to use it

## 1.2. The harder way: importing the jar and the pom

For projects with no maven, there is an alternative method to use Login Module:

NetBeans: [YouTube video](https://www.youtube.com/watch?v=OQOpYHwA1A0)
IntelliJ Idea: [Stack Overflow best answer](https://stackoverflow.com/a/1051705/13962387)
Eclipse: [Edureka answer](https://www.edureka.co/community/4028/how-to-import-a-jar-file-in-eclipse)

That's it, now you have Login Module in your software. Go to [methods](https://github.com/JorgeDress/loginModule/wiki/Get-Started#methods) for further information of how to use it.

## 1.3. Methods

For using the module, there are some methods that can help you. These are:

### 1.3.1. Running the program

Method | Complete call | Use | Arguments
--- | --- | --- | ---
login.mainFrame.main() | com.jorgedress.loginModule.login.mainFrame.main() | Displays the login window | String[] args (I recommend null)
register.mainFrame.main() | com.jorgedress.loginModule.register.mainFrame.main() | Displays the register window | String[] args (I recommend null)

### 1.3.2. Editing the parameters

The connection uses a default database (more info in the [connection](https://github.com/JorgeDress/loginModule/wiki/Connection) documents), but if you want you can make use of the next method to change the connection parameters:

Method | Complete call | Use | Arguments
--- | --- | --- | ---
register.ConnectionClass.setUrl | com.jorgedress.loginModule.register.ConnectionClass.setUrl | Set an alternative url to the DATABASE (not just to the server). Starts with jdbc:mysql://... | String newUrl
register.ConnectionClass.setUsername | com.jorgedress.loginModule.register.ConnectionClass.setUsername | Set the username for the custom database | String newUsername
register.ConnectionClass.setPassword | com.jorgedress.loginModule.register.ConnectionClass.setPassword | Set the username for the custom database | String newPw

## 1.4. After successful login:

For this make a while loop like this:

```java
while (sucefulLogin) {
    //HERE TODO AFTER SUCCESSFUL LOGIN
}
```