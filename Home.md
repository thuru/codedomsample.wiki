**Welcome to the codedomsample wiki!**

Use the below code to get the traditional get, set behavior in C# classes

`var field = new CodeMemberField`
  `{`
      `Attributes = MemberAttributes.Public | MemberAttributes.Final,`
      `Name = "MyProperty",`
      `Type = new CodeTypeReference(typeof(MyType)),`
  `};`

  `field.Name += " { get; set; }";`