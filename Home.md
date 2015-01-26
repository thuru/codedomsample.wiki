**Welcome to the codedomsample wiki!**

Use the below code to get the traditional get, set behavior in C# classes

_**var field = new CodeMemberField**_
_**{**_
   _**Attributes = MemberAttributes.Public | MemberAttributes.Final,**_
   _**Name = "MyProperty",**_
   _**Type = new CodeTypeReference(typeof(MyType)),**_
_**};**_

_**field.Name += "{ get; set; }";**_