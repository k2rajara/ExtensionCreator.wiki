The BasicBackend task for Joomla components creates a basic MVC for the administrator from a table in a remote MySQL database. In the following example, we use the customers table from the _classicmodels_ database which can be found [here](http://www.mysqltutorial.org/mysql-sample-database.aspx). The code we present below is implemented in the Classic models component.

In order for the program to connect to your MySQL database, put your database information in the file "TemplateManifests\config\database.xml". The default database in the "database.xml" file, which connects to [db4free.net](db4free.net), is shown below.

```xml
	<database>
		<databaseName>extcreator</databaseName>
		<server>db4free.net</server>
		<userid>ajoomladeveloper</userid>
		<password>vmGmBZJLF42c</password>
		<tablePrefix />
	</database>
```
After the database information is set up, the following line of code must be placed under the extension's _parameters_, with your database's name entered in the _databaseName_ field.

```xml
	<loadTemplate from="config/database.xml" select="databases/database[databaseName='extcreator']" />
```

Finally, the following task must be placed after the _Main_ task.
```xml
	<task name="BasicBackend">
	  <parameters>
		<table>customers</table>
		<nameObject>customer</nameObject>
		<nameObjectList>customers</nameObjectList>
		<canEdit>true</canEdit>
		<canCreate>true</canCreate>
		<menu>
		  <menu>true</menu>
		</menu>
	  </parameters>
	</task>
```
Note that _table_, _nameObject_, and _nameObjectList_ parameters are required parameters for the task to run correctly. The above code will create _MVC_ files in the administrator part of the site, allowing the user to view, edit, and create entries in the "customers" table from the classicmodels database. Additional customization of the fields extracted from the "customers" table can be made when the extension file is run.