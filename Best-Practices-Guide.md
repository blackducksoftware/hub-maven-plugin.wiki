## Recommended

We highly recommend that you specify the plugin directly in your pom file or create a common pom file that houses the plugin.  For example all of our Maven projects use a common-maven-parent (https://github.com/blackducksoftware/common-maven-parent) approach.   Please use [standard configuration](https://github.com/blackducksoftware/hub-maven-plugin/wiki) for this approach.  

## Not Recommended

For those users with a small handful of projects to configure, the standard documentation applies. 

One approach is the utilization of the maven settings.xml file and to configure the plugin inside a profile, the profile can then be selected as the "active" profile or fed to the maven build via the -P switch.

The location of your settings.xml is typically in your /users/{user name}/.m2/settings.xml 

The important step to remember when setting up plugins is the creation of the 'pluginGroup' outside of the profiles tag.

#### ****Note:  This is not recommended or supported by Maven itself, use at your own risk.****
----
    <pluginGroups>	
       <pluginGroup>com.blackducksoftware.integration</pluginGroup>  
    </pluginGroups> 
----
Upon setting the pluginGroup it is now possible to establish the plugin within an individual profile.

For example:
----
		<plugin>
			<groupId>com.blackducksoftware.integration</groupId>
			<artifactId>hub-maven-plugin</artifactId>
			<version>1.0.4</version>
				   <inherited>false</inherited>
				 <configuration>
			   <target>${project.basedir}</target>
		   </configuration>
				<executions>
					<execution>
						<id>create-bdio-file</id>
						<phase>package</phase>
						<goals>
							<goal>createHubOutput</goal>
							<goal>deployHubOutput</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
----

If your profile is the active profile, all package phase invocations will now create and deploy to the Black Duck Hub.  This is the simplest way to implement the plugin without needing to modify individual pom files.