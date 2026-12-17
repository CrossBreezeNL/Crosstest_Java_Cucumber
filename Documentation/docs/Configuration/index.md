# Configuration

CrossTest has several configuration options. The configuration below shows an example configuration that can be used.
The configuration should be stored in a file called XTestConfig.xml that is in the working directory of where Cucumber is running.
See the [schema file of the config](./CrossTestConfig.xsd)
The configuration can be [splitted in multiple files](./config_include.md)

Names must be unique within each type of configuration (DatabaseConfig, DatabaseServerConfig, ObjectTemplate, ProcessConfig, etc.), also across included files. Names are not case sensitive, except for CompositeObject names. Since version 1.1.0 CrossTest reports an error when the configuration contains a duplicate name; before, the first configuration with the name was used and the others were ignored without notice.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Set debug="true" for console debugging output-->
<!-- Set emptyStringValue to a string constant that can be used to set and check for empty string values -->
<XTestConfig debug="true" emptyStringValue="''">
	<CommandLineConfigs>
		<!-- CommandLineConfigs allow overriding the default shell used for commandline execution steps -->
		<!-- By default, cmd.exe /c is used on Windows and bash -c on other platforms -->
		<!-- All attributes except name are optional; omitted attributes fall back to OS defaults -->
		<CommandLineConfig name="powershell"
			tool="powershell.exe" toolFlags="-Command"/>
		<!-- Use workingDirectory to set the working directory for the process -->
		<CommandLineConfig name="custom_workdir"
			workingDirectory="C:\temp"/>
		<!-- Use timeout (in seconds) to limit how long a command can run. 0 = no timeout (default) -->
		<CommandLineConfig name="short_timeout"
			timeout="30"/>
	</CommandLineConfigs>
	<CompositeObjects>
        <!-- Composite objects can be configured in the config or defined/modified via step sentences -->
		<CompositeObject name="Customer">
			<!-- Composite object without explicit key definition -->
			<!-- Insert in key tables is distinct based on the fields present in the sample data -->			
			<ContextTables>
				<ContextTable tableName="CUST_SAT" databaseConfigName="demo"/>						
			</ContextTables>
			<KeyTables>
				<KeyTable tableName="CUST_HUB" databaseConfigName="demo"/>
			</KeyTables>
		</CompositeObject>
		<CompositeObject name="CustomerWithKeyDefinition">
			<!-- Composite object with explicit key definition -->
			<!-- Based on defined key fields, only first occurence of key fields is inserted in key tables -->
			<ContextTables>
				<ContextTable tableName="CUST_SAT" databaseConfigName="source"/>						
			</ContextTables>
			<!-- Explicitly define key fields for the composite object -->
			<KeyFields>
				<KeyField>CUST_ID</KeyField>
			</KeyFields>
			<KeyTables>
				<KeyTable tableName="CUST_HUB" databaseConfigName="source"/>
			</KeyTables>
		</CompositeObject>		
	</CompositeObjects>
	<CredentialProviders>
		<!-- A credentialprovider can be used to obtain credentials such as usernames or passwords. By implementing a custom credential Provider -->
		<!-- you can have configuration files without plain text username and passwords stored -->
		<!-- A credential provider can be created in a project by implementing the com.xbreeze.xtest.modules.security.CredentialProvider interface. -->
		<!-- By adding a entry for the custom credential provider in the config such as below the credentialprocider is dynamically loaded at runtime. -->
		<!-- To activate the credentialprovider, set it on a database server config or on a property in a process server config.  -->
		<CredentialProvider name="testProvider" providerClass="com.xbreeze.xtest.test.TestCredentialProvider">
			<Properties>
				<!-- Set of properties passed to the credential provider during initialization -->			
				<Property name="testProperty" value="The test value" />
			</Properties>
		</CredentialProvider>
	</CredentialProviders>
	<DatabaseConfigs>	
		<!-- the command timeout is in seconds and specifieds how long CrossTest waits for a command to finish. if not specified CrossTest uses the JDBC  --> <!-- settings if any or waits indefinitely-->	
		<!-- if quoteObjectNames is set to true (default is no) all table and column names are enclosed in double quotes (needed for names with special characters or reserved words), except for those in executing sql --> <!-- queries or statements, since these can be typed using quotes where desired-->
		<DatabaseConfig 
			name="demo" 
			databaseServerConfigName="test"		
			schema="dbo"
			template="demo"						
			commandTimeOut ="4"
			quoteObjectNames="true"/>	
	</DatabaseConfigs>
	<DatabaseServerConfigs>
        <!-- The JDBC driver used should be available on the class path and is loaded at runtime -->
        <!-- SQL Server JDBC driver 10 and newer encrypts connections by default; trustServerCertificate=true accepts a self-signed server certificate (f.e. a local development server) -->
		<!-- With the setSchemaTemplate attribute a template can be set for a SQL statement used to set the current schema or database. {SCHEMA} will be replaced by the schema attribute from the database config -->
		<!-- With reuseConnections="true" (default false) a connection is kept open at the end of a scenario and reused by the next scenario on the same thread, see Reusing connections below -->
		<DatabaseServerConfig 
			name="test" 
			JDBCUrl="jdbc:sqlserver://localhost:1436;databaseName=TestDB;trustServerCertificate=true" 
			username="USERNAME" 
			password ="PASSWORD"
			setSchemaTemplate="DATABASE {SCHEMA};"
			reuseConnections="true"
			credentialProvider="testProvider" />  		
	</DatabaseServerConfigs>
	<ObjectTemplates>
        <!-- Object template can be used to add prefix, suffix and default attributes to a database config -->		
        <!-- Object templates are hierarchical, a parent template can be defined on a template so the child template inherits all that is configured on the parent (and its ancestors) -->
		<ObjectTemplate name="demo">
			<Attributes>
				<Attribute name="CREATE_DD" value="2010-01-01" />
				<Attribute name="CUST_ID" seed="1" increment="1"/>
			</Attributes>
		</ObjectTemplate>
		<ObjectTemplate name="newdemo">
			<Attributes>
				<Attribute name="CREATE_DD" value="2020-01-01" />
			</Attributes>
		</ObjectTemplate>
	</ObjectTemplates>
	<ProcessConfigs>
        <!-- The prefix is applied to the process name that is used in the step sentence -->
		<ProcessConfig name="demo" container="Demo" processServerConfigName="demo" prefix="wf_m_">
			<Parameters>
				<!-- Parameters that are passed to the PowerCenter workflow -->
				<Parameter name="$$WFL_CustParam1" value="first"/>
				<Parameter name="$$WFL_CustParam2" value="second"/>
			</Parameters>
		</ProcessConfig>
		    <!-- Process config referencing the task execution engine -->
		<ProcessConfig name="demotask" container="Demo" processServerConfigName="demotask" prefix=""/>
		<!-- Commandline process configs do not need a processServerConfigName or container. -->
		<!-- The command is assembled from reserved parameters and arguments provided in the feature file. -->
		<!-- See the Process steps documentation for details on command assembly. -->
		<ProcessConfig name="dbt">
			<Parameters>
				<!-- The base command to execute -->
				<Parameter name="command" value="dbt run"/>
				<!-- Arguments appended at the end of the assembled command -->
				<Parameter name="ending_args" value="--target dev"/>
				<!-- Formatting for grouped (dot-notation) arguments -->
				<Parameter name="group_format" value="&quot;{{entries}}&quot;"/>
				<Parameter name="group_entry_format" value="'{key}': '{value}'"/>
				<Parameter name="group_entry_separator" value=", "/>
			</Parameters>
		</ProcessConfig>
		<!-- Commandline process config with a CommandLineConfig binding -->
		<!-- The commandLineConfigName attribute binds this process config to a specific CommandLineConfig -->
		<ProcessConfig name="dbt_custom_shell" commandLineConfigName="powershell">
			<Parameters>
				<Parameter name="command" value="dbt run"/>
				<Parameter name="ending_args" value="--target dev"/>
			</Parameters>
		</ProcessConfig>
		<!-- Commandline process config with default argument values -->
		<!-- Parameters that are not reserved names become regular argument defaults -->
		<ProcessConfig name="mytool">
			<Parameters>
				<Parameter name="command" value="mytool export"/>
				<!-- These are regular argument defaults, included unless overridden in the feature table -->
				<Parameter name="path" value="c:\data"/>
				<Parameter name="format" value="csv"/>
			</Parameters>
		</ProcessConfig>
		<!-- Java-style arguments with custom key prefix and separator -->
		<ProcessConfig name="java_app">
			<Parameters>
				<Parameter name="command" value="java -jar app.jar"/>
				<Parameter name="arg_key_prefix" value="-D"/>
				<Parameter name="arg_key_value_separator" value="="/>
			</Parameters>
		</ProcessConfig>
	</ProcessConfigs>
	<ProcessServerConfigs>
        <!-- The executionClass specifies the process executor, in this example our Informatica PowerCenter process executor -->
        <!-- The jar file containing the executor should be available on the classpath and is loaded at runtime -->
        <!-- The Properties collection is executor-specific, this example shows the properties needed for the PowerCenter executor -->
		<ProcessServerConfig 
			name="demo"             
			executionClass="com.xbreeze.xtest.process.informaticapowercenter.execution.InformaticaPowerCenterExecutor"
			serverUrl="http://10.1.0.5:7333/wsh/services/BatchServices/DataIntegration">
				<Properties>
					<Property name="UserName" value="USER" />
					<Property name="Password" value="PASSWORD" credentialProvider="testProvider"/>
					<Property name="Domain" value="InfaDemo"/>
					<Property name="Repository" value="InfaDemo-RS"/>
					<Property name="IntegrationService" value = "InfaDemo_IS"/>
				</Properties>
			</ProcessServerConfig>
			<ProcessServerConfig 
			name="demotask"             
			executionClass="com.xbreeze.xtest.process.informaticapowercenter.execution.InformaticaPowerCenterTaskExecutor"
			serverUrl="http://10.1.0.5:7333/wsh/services/BatchServices/DataIntegration">
				<Properties>
					<Property name="UserName" value="USER" />
					<Property name="Password" value="PASSWORD" credentialProvider="testProvider"/>
					<Property name="Domain" value="InfaDemo"/>
					<Property name="Repository" value="InfaDemo-RS"/>
					<Property name="IntegrationService" value = "InfaDemo_IS"/>
				</Properties>
			</ProcessServerConfig>
	</ProcessServerConfigs>
</XTestConfig>
```

## Reusing connections
By default CrossTest opens a new connection for each DatabaseServerConfig a scenario uses, and closes it after the scenario (see [Close connections](../Steps/Context.md#close-connections)). On database servers where logging on and off takes long compared to the test itself, that overhead can make up most of the test run, especially when many short scenarios run in parallel threads.

With `reuseConnections="true"` on a DatabaseServerConfig, the connection is kept open at the end of a scenario and handed to the next scenario that runs on the same thread:

```xml
<DatabaseServerConfig 
    name="test" 
    JDBCUrl="jdbc:sqlserver://localhost:1436;databaseName=TestDB;trustServerCertificate=true" 
    username="USERNAME" 
    password ="PASSWORD"
    reuseConnections="true" />
```

What happens at the end of a scenario:

 * An open transaction is rolled back, as it is without the option. This includes scenarios with the @Transactional tag and servers with `transactional="true"`.
 * AutoCommit is switched back on.
 * The connection is kept for the same DatabaseServerConfig on the same thread. When the rollback or the reset fails, the connection is closed instead and the next scenario opens a new one.

When the next scenario starts:

 * CrossTest checks that the kept connection still responds (JDBC `isValid`, with a 10 second timeout). If it doesn't, the connection is closed and a new one is opened.
 * The schema is set again (with `setSchemaTemplate` when configured), and a transaction is started again when the scenario needs one.

The kept connections are closed when the test run ends. Because each thread has its own connections, the number of open connections is at most the number of threads times the number of DatabaseServerConfigs used.

Things to take into account:

 * Only the transaction, AutoCommit and the current schema are reset. Other session state that a scenario changes stays for the next scenario, for example temporary tables, session variables or session settings changed with a SQL statement.
 * Changes made outside a transaction are committed, with or without this option. Scenarios that run without a transaction must clean up their own data, as before.
 * The option is off by default. Enable it per DatabaseServerConfig, for example only for the server the tests run most scenarios on.


