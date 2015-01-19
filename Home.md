Root Suite

<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="RootSuite" verbose="2" parallel="false">
    <suite-files>
        <suite-file path="./test001.xml" />
        <suite-file path="./test002.xml" />
    </suite-files>
    <listeners>
  <listener class-name="atu.testng.reports.listeners.ATUReportsListener"></listener>
  <listener class-name="atu.testng.reports.listeners.ConfigurationListener"></listener>
  <listener class-name="atu.testng.reports.listeners.MethodListener"></listener>
  </listeners>
</suite>

==================================================================================================================
Main suite

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="Main Suite" parallel="false">
	<test name="Test 002">
		<classes>
			<class name="scripts.TC002_Login"/>
		</classes>
	</test>
</suite>

=================================================================================================================
Test Suite

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="Test Suite" parallel="false">
	<test name="Test 001">
		<classes>
			<class name="scripts.TC001_Login"/>
		</classes>
	</test>
</suite>
