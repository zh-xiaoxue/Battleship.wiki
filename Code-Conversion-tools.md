Finding an appropriate tool for converting the VB code into C# was a challenge since there were a lot of code converters available on the internet for download however none of which guaranteed the consistency and integrity of the converted code.

Having researched online, I have tried converting the code from VB code using an online too called "Telerik" which had been recommended by many coders just for the sake of checking how well it does its job. However, even though it was capable of converting the code, the process had to had being manually done for each and every file in the project and also did not encapsulate the code in a single namespace which also had to be done manually, and resulted in around 300 errors after compilation
 Therefore I had to look deeper into this. 

After further research, I have found a plugin tool for Visual Studio (in the Visual Studio Market Place). the link to the converter : https://marketplace.visualstudio.com/items?itemName=SharpDevelopTeam.CodeConverter
By using this, code can be converted from within Visual Studio either file by file or the entire project as once and this converter did encapsulate all the related classes within one namespace which saved a lot of time and effort. 


