This tutorial assumes a basic understanding of what Java is: if you don't know nothing about Java, feel free to ask or search online for tutorials.


## 1. Java Version ##

MarteEngine require Java **6** (Java Developer Kit when you develop, Java Runtime Engine when you run), you can download from [[java web page|http://www.java.com/]]

If you have already installed Java, check your installed version and write into your command line **java -version**


## 2. IDE ##

MarteEngine is developed with [[Eclipse|http://eclipse.org]] (Helios version) but you can use it with your favourite Integrated Developement Enviroment.


## 3. Setup your first project ##

### 3.1 Fast Way ###

1. download [[Marte Engine Template Project|http://jpacman.googlecode.com/files/MarteEngineTemplateProject-0.2.zip]]
2. unzip it
3. import/copy into your Eclipse workspace
4. run test/HelloWorldTest

### 3.2 Complete way ###

1. download last version of [[MarteEngine here|http://jpacman.googlecode.com/files/marteEngine.jar]]
2. open Eclipse and create a new Java project and name it Test
3. create lib directory into Test project and copy MarteEngine jar
4. download [[Slick full distribution|http://slick.cokeandcode.com/]]
5. copy from Slick full distribution slick.jar, lwjgl.jar into your Test project lib directory
6. copy native files for lwjgl that match your system (windows, linux or mac) and unzip into a lib/native directory of your Test Project
7. right click->Properties from Eclipse on lwjgl, select Native Library: use Workspace location and select lib/native

Now your system is ready to develop with MarteEngine, go to [[Hello World tutorial|https://github.com/Gornova/MarteEngine/wiki/Hello-World]]