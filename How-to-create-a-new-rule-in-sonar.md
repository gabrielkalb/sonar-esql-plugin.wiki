How to create a new rule in sonar by Gabriel Felipe Kalb

1) Rules are at project “esql-checks” inside the pakage “com.exxeta.iss.sonar.esql.check”

![](https://github.com/gabrielkalb/imgs/blob/master/01.png)

2) The ideia is to create a rule that verify if a variable name of type REFERENCE starts with "ref". So we need create a new Class inside the package “com.exxeta.iss.sonar.esql.check”, I will call the Class "ReferenceVariableNameCheck".

![](https://github.com/gabrielkalb/imgs/blob/master/02.png)

3) Include the annotation @Rule, and give an ID to the Rule in the atribute “Key”

![](https://github.com/gabrielkalb/imgs/blob/master/03.png)

4) Our rule is going to look at the variable name, so where can we know the name and type of a variable? At Declare statement right?
Basically what we need to do is verify all DECLARE statements where type is REFERENCE.
Before we continue to develop our rule, lets understand a little more about the plugin. See that in the project “esql-frontend” we have the package “com.exxeta.iss.sonar.esql.tree.impl.statement”, in this package we have all ESQL statements:

![](https://github.com/gabrielkalb/imgs/blob/master/04.png)

5) We are going to use the Statement DECLARE, so let look at the Class:

![](https://github.com/gabrielkalb/imgs/blob/master/05.png)

6) Bellow some imagens to understand better the class:

![](https://github.com/gabrielkalb/imgs/blob/master/06.png)

![](https://github.com/gabrielkalb/imgs/blob/master/07.png)

![](https://github.com/gabrielkalb/imgs/blob/master/08.png)

![](https://github.com/gabrielkalb/imgs/blob/master/09.png)

![](https://github.com/gabrielkalb/imgs/blob/master/10.png)

7) Now I think that you understand a litte more about the plugin.
Returning to our Class include a extension to Class "DoubleDispatchVisitorCheck".
The Class "DoubleDispatchVisitorCheck" have a method called "visitDeclareStatement" that run for every DECLARE in the .ESQL file.

![](https://github.com/gabrielkalb/imgs/blob/master/11.png)

8) Now Override the method visitDeclareStatement

![](https://github.com/gabrielkalb/imgs/blob/master/12.png)

9) Before continue, lets test so we can see what happens here, include some System.out.println:

![](https://github.com/gabrielkalb/imgs/blob/master/13.png)

10) So, when we finish the Rule how can we test it? I think the best way is to create a Unit Test with JUnit and see thinks in the console.

![](https://github.com/gabrielkalb/imgs/blob/master/14.png)

11) In this package(as showed in the image above) create the Class “ReferenceVariableNameCheckTest”

![](https://github.com/gabrielkalb/imgs/blob/master/15.png)

12) EsqlCheckVerifier.verify  is a method that will execute the class we create, see that the first parameter is the Class we have created, and the second parameter is an ESQL file.
Bellow the ESQL File and where you create it:

![](https://github.com/gabrielkalb/imgs/blob/master/16.png)

![](https://github.com/gabrielkalb/imgs/blob/master/17.png)

13) Finally run maven “clean install”

![](https://github.com/gabrielkalb/imgs/blob/master/18.png)

14) In Console have been write corretly the Variable Name and its Type:

![](https://github.com/gabrielkalb/imgs/blob/master/19.png)

15) Now as you can print thinks in console, it became easier to create the Rule.
In ESQL file add more REFERENCE variables to be tested:

![](https://github.com/gabrielkalb/imgs/blob/master/20.png)

16) And our logic:

![](https://github.com/gabrielkalb/imgs/blob/master/21.png)

17) Run maven again and see the console:

![](https://github.com/gabrielkalb/imgs/blob/master/22.png)

18) The method "visitDeclareStatement" is executed for every DECLARE statement.
Include "addIssue" to generate an issue in sonar:

![](https://github.com/gabrielkalb/imgs/blob/master/23.png)

19) Lets improve our test.
.atLine > assign the exactly line that have a problem
.withMessage > to see if the Rule are giving us the right message.

![](https://github.com/gabrielkalb/imgs/blob/master/24.png)

20) Looking at our ESQL file, note that in line 10 we have a problem, a variable REFERENCE that not start with "ref"

![](https://github.com/gabrielkalb/imgs/blob/master/25.png)

21) Now running maven the test will be sucessfully executed (remember to remove system.out.println):

![](https://github.com/gabrielkalb/imgs/blob/master/26.png)

22) The Rule is ready now, what more we need to do? Well, first we need to add it do CheckList:

![](https://github.com/gabrielkalb/imgs/blob/master/27.png)

23) Second, create a json file and na HTML with the documentation of the rule in the folder:

![](https://github.com/gabrielkalb/imgs/blob/master/28.png)

24) Create a file named "ReferenceVariableName.json"

![](https://github.com/gabrielkalb/imgs/blob/master/29.png)

25) and now the HTML file ReferenceVariableName.html 

![](https://github.com/gabrielkalb/imgs/blob/master/30.png)

26) Run maven again to generate .jar file:

![](https://github.com/gabrielkalb/imgs/blob/master/31.png)

27) Copy the ,jar file to sonarqube\extensions\plugins” and restart sonar, open sonar and go to Rules and find our new rule:

![](https://github.com/gabrielkalb/imgs/blob/master/32.png)

28) Click in the rule and see the details that we configure in .json and html:

![](https://github.com/gabrielkalb/imgs/blob/master/33.png)