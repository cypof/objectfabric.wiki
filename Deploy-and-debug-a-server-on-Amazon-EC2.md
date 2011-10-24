ObjectFabric deployment tools are based on Apache Ant, which is a breeze to run from a command line and is built-in if you use Eclipse. Here is how to deploy our Hello Word sample server to Amazon EC2 starting from scratch:

### 1. Start an Amazon Linux AMI
   * Click Signup For Amazon EC2 at [http://aws.amazon.com](http://aws.amazon.com)
   * Follow the registration until reaching the [AWS Management Console](https://console.aws.amazon.com/ec2/home#s=Instances)
   * Go to the EC2 tab and click Launch Instance
   * Select an AMI, e.g. Basic 32-bit Amazon Linux AMI
   * Click Continue until reaching Create a new Key Pair, download it
   * Create a new Security Group, type Port range: 8080 and Add Rule
   * Launch

### 2. Download a [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html), [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads), and [ObjectFabric](https://github.com/ObjectFabric/ObjectFabric/archives/master)

### 3. Unzip and import ObjectFabric projects in Eclipse

   ![Import Projects](images/import.png)

### 4. Write settings about your EC2 instance to objectfabric.examples/build.xml
   * Set ‘public dns‘ from AWS Management Console bottom panel for your instance
   * Point ‘private key’ to your Key Pair downloaded before

### 5. Run Ant tasks to build and deploy the sample
   * In Eclipse, go to the Ant window (menu Window -> Show View -> Ant)
   * Drag and drop the build files (objectfabric/build.xml & objectfabric.examples/build.xml)
   * Run (double click) task ‘jar’ in objectfabric to build objectfabric.jar 
   * Run task ‘open command line and debug port’ in objectfabric.examples
      * On first execution, type yes to add the ec2 instance to known_hosts
   * Run task ‘deploy and start’ in objectfabric.examples

   ![Ant Tasks](images/deploy.png)

### 6. Test your server using objectfabric.examples/part01/helloworld/Client.java
   * Change “localhost” to your instance public DNS
   * Launch by right-clicking Client.java in Package Explorer -> Debug As -> Java app
### 7. You’re all set!
   * You can deploy your own server by customizing build.xml from objectfabric.examples
