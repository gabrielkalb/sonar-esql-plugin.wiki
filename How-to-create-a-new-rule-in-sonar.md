How to create a new rule in sonar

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

