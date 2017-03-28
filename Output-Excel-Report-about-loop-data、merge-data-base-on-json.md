大家好。有天跟郑伟同学讨论excel报表输出的时候。我们经常的做法是，定义excel模板，模板里有一系列变量对应着对象的值映射（如<%name，对应对象中一个name属性），我就在想，现在是json数据比较流行的时代，是否可以定义一个模板属性，直接解析json呢。而且，模板的变量像js一样的表达方式，比如datas.people.dept[n].deptname，诸如此类。通过json数据很容易的写模板，通过模板很容易的看出json数据的层次结构。基于此开发了次小项目。


 String people = "{ \"programmers\": [ { \"firstName\": \"Brett\", \"lastName\":\"McLaughlin\", \"email\": \"aaaa\" }," +
		    			"{ \"firstName\":\"Jason\", \"lastName\":\"Hunter\", \"email\":\"bbbb\" }," +
		    			"{ \"firstName\": \"Elliotte\", \"lastName\":\"Harold\", \"email\": \"cccc\" }]," +
		    			"\"authors\": [" +
		    			"{ \"firstName\": \"Isaac\", \"lastName\": \"Asimov\", \"genre\": \"science fiction\" }," +
		    			"{ \"firstName\": \"Tad\", \"lastName\": \"Williams\", \"genre\": \"fantasy\" }," +
		    			"{ \"firstName\": \"Frank\", \"lastName\": \"Peretti\", \"genre\": \"christian fiction\" }]," +
		    			" \"musicians\": [ " +
		    			"{ \"firstName\": [{\"AA\":\"Eric\",\"BB\":\"Eric2\"},{\"AA\":\"Fric\",\"BB\":\"Fric2\"}], \"lastName\": \"Clapton\", \"instrument\": \"guitar\" }," +
		    			"{ \"firstName\": [{\"AA\":\"Sergei\",\"BB\":\"Sergei2\"},{\"AA\":\"Tric\",\"BB\":\"Tric2\"}], \"lastName\": \"Rachmaninoff\", \"instrument\": \"piano\" }] }"

模板规则很简单：如上面的json数据，以key作为层进，
如：programmers[0].firstName,该含义是取programmers数组索引0的firtName
如：programmers[1].firstName,该含义是取programmers数组索引0的firtName
如：programmers[n].firstName,该含义是去programmers数组所有的firtName
如：musicians[n].firstName[n].AA,该含义是取musicians数组所有的firtName数组中所有的AA
就如同操作js一样。
模板定义好了，指定json数据即可导出excel
调用方法：new JsonHandle().josnToExcel(tempFilePath, people, outputFilePath);