First what you need to do is to include in kotlin maven plugin java compilation arg that parameters would show their names in byte code.  
Just copy and paste this code below into your plugins tag in maven file if you don't know what are you doing.
```xml
<build>
	<plugins>
		<plugin>
			<groupId>org.jetbrains.kotlin</groupId>
			<artifactId>kotlin-maven-plugin</artifactId>
			<version>${kotlin.version}</version> <!-- Change this to your kotlin version -->
			<executions>
				<execution>
					<id>compile</id>
					<phase>compile</phase>
					<goals>
						<goal>compile</goal>
					</goals>
				</execution>
				<execution>
					<id>test-compile</id>
					<phase>test-compile</phase>
					<goals>
						<goal>test-compile</goal>
					</goals>
				</execution>
			</executions>
			<configuration>
				<jvmTarget>16</jvmTarget>
				<args>
					<arg>-java-parameters</arg>
				</args>
			</configuration>
		</plugin>
		<plugin>
			<groupId>org.apache.maven.plugins</groupId>
			<artifactId>maven-shade-plugin</artifactId>
			<version>3.2.4</version>
			<executions>
				<execution>
					<phase>package</phase>
					<goals>
						<goal>shade</goal>
					</goals>
					<configuration>
						<createDependencyReducedPom>false</createDependencyReducedPom>
					</configuration>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
```
Next set of things is to include this as dependency and shade it in just follow jitpack.io tutorial  
[JitPack Site](https://jitpack.io/#LupusVirtute/LupusCMDFramework)