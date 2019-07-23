# Starting with the tf-s3 Example

1. Clone the [terraform-maven](../../) project and checkout the `master` branch.

2. Navigate to the `examples/tf-s3` directory.

3. Notice that the directory structure conforms to the standard Maven project structure.
  * src - all the source files
    * main - the main source files
      * tf - the Terrform language files
        * s3 - the standard single S3 Terraform module
        * s3_replicated - the S3 replication source module; where replication is source -> dest
    * test - contains the test source files
      * groovy - the Groovy Spock tests 

4. Run the included tests and install the maven artifact in your local maven repository by typing `mvn install` from the `examples/tf-s3` directory. It will take a few minutes.

_**Note: Step 4 assumes that you have already [configured your AWS credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)_

5. Run a plan on the s3 module by typing `tf:plan -DtfRootModuleDir=s3`

6. Apply the s3 Terraform config by typing `tf:apply -DtfRootModuleDir=s3`

7. Destroy the s3 bucket you just configured in step 6 by typing `tf:destroy -DtfRootModuleDir=s3`

# Starting a New Project from Scratch

1. Create a folder with the same name of your project (e.g. tf-mvn-project)

2. Create a text file called pom.xml in the root of your project (i.e in the tf-maven-project directory).

3. Put the following text in your pom.xml.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.myexample</groupId>
  <artifactId>tf-maven-project</artifactId>
  <version>1.0-SNAPSHOT</version>

  <name>terraform maven project</name>
  <description>A sample Terraform Maven project</description>
</project>
```

4. Update the POM [as specified in the README.md](https://github.com/deliveredtechnologies/terraform-maven#setting-up-a-terraform-maven-project).

5. Create the following directory structure under the tf-maven-project project directory.

  * src
    * main
      * tf
        * root <- This is your root module. Your Terraform configuration files go in here.

6. Add your Terraform root module configuration to the src->main->root directory.

7. Run the `mvn install` command from the tf-maven-project directory to install the module into your local maven repository.

8. Run a plan on your Terraform configuration by typing `mvn tf:plan`.

9. Apply the Terraform configuration by typing `mvn tf:apply`.

10. Destroy the Terraform configuration you just provisioned by typing `mvn tf:destroy`
 