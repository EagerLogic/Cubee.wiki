# Adding dependency
If you want to use Cubee in your project, than you need to add the cubee-x.x.jar to your project as a dependency. You can do it simply downloading the jar file from this GitHUB project, or adding a Maven dependency.

## Maven
Cubee uses the Maven build system, so if you had a GWT Maven you can add Cubee simply by adding a Maven dependency to your project's POM:

    <dependency>
        <groupId>com.eagerlogic.cubee</groupId>
        <artifactId>cubee</artifactId>
        <version>0.2</version>
    </dependency>

## Ant 
You can also use Cubee in your Ant project. You can find the java jar files in the releases menu of this GitHUB project.

# Adding Cubee as a GWT dependency
After you added Cubee as a library in your project, you need to tell GWT that you want to use Cubee. In your module's xxxx.gwt.xml file, you need to add an inherite line:

    <inherits name="com.eagerlogic.cubee.Cubee"/>

Now your module's gwt.xml file looks similar like this:

    <module>
        <inherits name="com.google.gwt.user.User"/>
        <inherits name="com.eagerlogic.cubee.Cubee"/>

        <entry-point class="org.example.yourproject.client.MainEntryPoint"/>
    
        <source path='client'/>
    </module>

# Next steps
Now you are ready to use Cubee in your project. For a hello world example see: [Hello World tutorial](https://github.com/EagerLogic/Cubee/wiki/Tutorial:-Hello-World!)

    

