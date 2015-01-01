Data folder
Login.xls
UserName	Password
babu@testleaf.com	test@123
cynthia@testleaf.com	test@123

Report
MHS Login-Run0.xlsx
Step No	Description	Status
1	Element with id :land_username is found and value :babu@testleaf.com entered successfully..	SUCCESS
2	Element with name :txtPassword is found and value :test@123 entered successfully..	SUCCESS
3	Element with css :input[type='image'] is found and clicked successfully..	SUCCESS
4	Element with text :Logout is found and clicked successfully..	SUCCESS
5	The application is closed successfully..	SUCCESS

MHS Login-Run1.xlsx
Step No	Description	Status
1	Element with id :land_username is found and value :cynthia@testleaf.com entered successfully..	SUCCESS
2	Element with name :txtPassword is found and value :test@123 entered successfully..	SUCCESS
3	Element with css :input[type='image'] is found and clicked successfully..	SUCCESS
4	Element with text :Logout is found and clicked successfully..	SUCCESS
5	The application is closed successfully..	SUCCESS

SRc folder
Project folder

DataInputProvider.java
package project;
import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.util.ArrayList;
import org.apache.poi.xssf.usermodel.XSSFRow;
import org.apache.poi.xssf.usermodel.XSSFSheet;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

public class DataInputProvider {
	
	public static ArrayList<ArrayList<String>> getSheet(String dataSheetName) throws IOException{
		
		ArrayList<ArrayList<String>> data = new ArrayList<ArrayList<String>>();
		
		try {
			FileInputStream fis = new FileInputStream(new File(System.getProperty("user.dir")+"\\data\\"+dataSheetName+".xlsx"));
			XSSFWorkbook workbook = new XSSFWorkbook(fis);
			XSSFSheet sheet = workbook.getSheet("Sheet1");	
			
			// get the number of rows
			int rowCount = sheet.getLastRowNum();
			
			// get the number of columns
			int columnCount = sheet.getRow(0).getLastCellNum();
			
			// loop through the rows
			for(int i=1; i <rowCount+1; i++){
				try {
					XSSFRow row = sheet.getRow(i);
					ArrayList<String> record = new ArrayList<String>();

					for(int j=0; j <columnCount; j++){ // loop through the columns
						try {
							record.add(row.getCell(j).getStringCellValue()); // add to the record
						} catch (Exception e) {
							// TODO Auto-generated catch block
							e.printStackTrace();
						}				
					}
					data.add(record);
					
				} catch (Exception e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
			}
			workbook.close();
			
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
		return data;

	}

}


ExcelReporter.java

package project;

import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;

import org.apache.poi.xssf.usermodel.XSSFRow;
import org.apache.poi.xssf.usermodel.XSSFSheet;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import atu.testng.reports.ATUReports;
import atu.testng.reports.logging.LogAs;
import atu.testng.selenium.reports.CaptureScreen;
import atu.testng.selenium.reports.CaptureScreen.ScreenshotOf;


public class ExcelReporter {

	private static XSSFWorkbook workbook = null;
	private static XSSFSheet sheet = null;
	private static XSSFRow row = null;

	/*
	 * this method creates the header for reporter
	 */
	static void createReportHeader(String testcaseSheetName) {
		
		workbook = new XSSFWorkbook();
		sheet = workbook.createSheet(testcaseSheetName);
		row = sheet.createRow(0);
		
		// row.createCell(0).setCellValue("SNo");
		row.createCell(0).setCellValue("Step No");
		row.createCell(1).setCellValue("Description");
		row.createCell(2).setCellValue("Status");
	}

	static void flushWorkbook(String testCaseName) throws IOException {
		FileOutputStream fos = new FileOutputStream(new File(System.getProperty("user.dir")+"\\report\\"+testCaseName+".xlsx"));
		workbook.write(fos);
	}

	static void reportStep(String desc, String status) {
		row = sheet.createRow(sheet.getLastRowNum()+1);
		row.createCell(0).setCellValue(sheet.getLastRowNum());
		row.createCell(1).setCellValue(desc);
		row.createCell(2).setCellValue(status);
		
		if(status.toUpperCase().equals("SUCCESS"))
			ATUReports.add("Pass Step", LogAs.PASSED, new CaptureScreen(ScreenshotOf.DESKTOP));
		else
			ATUReports.add("Fail step", LogAs.FAILED, new CaptureScreen(ScreenshotOf.DESKTOP));
	}

}

WrapperMethods.java

package project;

import java.io.File;
import java.io.IOException;
import java.util.concurrent.TimeUnit;

import org.apache.commons.io.FileUtils;
import org.openqa.selenium.By;
import org.openqa.selenium.NoSuchElementException;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebDriverException;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.ie.InternetExplorerDriver;
import org.openqa.selenium.support.ui.Select;

import atu.testng.reports.ATUReports;

public class WrapperMethods {
	
	WebDriver driver;
	int i=0;
	private String testCaseName;
	private int dataSet;
	
	public WrapperMethods(String testCaseName, int dataSet){
		this.testCaseName = testCaseName;
		this.dataSet = dataSet;
		System.setProperty("atu.reporter.config", "atu.properties");
	}
	
	public WebDriver invokeApplication(String browser, String url){
		
		ExcelReporter.createReportHeader(testCaseName);
		try {
			if(browser.toLowerCase().equals("ie")){
				System.setProperty("webdriver.ie.driver", "..\\drivers\\IEDriverServer.exe");
				driver = new InternetExplorerDriver();
			}
			else if(browser.toLowerCase().equals("chrome")){ 
				System.setProperty("webdriver.chrome.driver", "..\\drivers\\ChromeDriver.exe");
				driver = new ChromeDriver();
			}
			else{
				driver = new FirefoxDriver();
			}
			
			ATUReports.setWebDriver(driver);
			ATUReports.indexPageDescription = "TestLeaf Demo Project";

			driver.get(url);
			driver.manage().window().maximize();
			driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
			
		} catch (WebDriverException exception) {
			ExcelReporter.reportStep("Driver could not found !!!","FAILURE");
		}
		
		return driver;
	}
	
	public void enterValueById(String id, String value){
		try {
			driver.findElement(By.id(id)).clear();
			driver.findElement(By.id(id)).sendKeys(value);
			ExcelReporter.reportStep("Element with id :"+id+" is found and value :"+value+" entered successfully..","SUCCESS");
			
		} catch (NoSuchElementException exc) {
			ExcelReporter.reportStep("Element with id :"+id+"could not found..","FAILURE");
		} catch (WebDriverException e) {
			ExcelReporter.reportStep("Driver could not found !!!","FAILURE");
		} finally{			
			takeSnapshot();
		}
				
	}
	
	public void enterValueByName(String name, String value){
		try {
			driver.findElement(By.name(name)).clear();
			driver.findElement(By.name(name)).sendKeys(value);
			ExcelReporter.reportStep("Element with name :"+name+" is found and value :"+value+" entered successfully..","SUCCESS");

		} catch (NoSuchElementException exc) {
			ExcelReporter.reportStep("Element with name :"+name+"could not found..","FAILURE");

		} catch (WebDriverException exception){
			ExcelReporter.reportStep("Driver could not found !!!","FAILURE");
		} finally{
			takeSnapshot();
		}
	}
	
	public void selectDropdownValueById(String id, int index){
			try {
				WebElement element = driver.findElement(By.id(id));
				Select dropDownElement = new Select(element);
				dropDownElement.selectByIndex(index);
				ExcelReporter.reportStep("Element with id :"+id+" is found and index :"+index+" selected successfully..","SUCCESS");
			} catch (NoSuchElementException exception) {
				ExcelReporter.reportStep("Element with id :"+id+"could not found..","FAILURE");
			} catch (WebDriverException e){
				ExcelReporter.reportStep("Driver could not found !!!","FAILURE");
			} finally{
				takeSnapshot();
			}
	}
	
	public void linkClickByText(String text){
		
			try {
				driver.findElement(By.linkText(text)).click();
				ExcelReporter.reportStep("Element with text :"+text+" is found and clicked successfully..","SUCCESS");
			} catch (NoSuchElementException e) {
				ExcelReporter.reportStep("Element with text :"+text+"could not found..","FAILURE");
			} catch (WebDriverException exe){
				ExcelReporter.reportStep("Driver could not found !!!","FAILURE");
			} finally{
				takeSnapshot();
			}
	}

	public void clickByCSS(String css){
		
		try {
			driver.findElement(By.cssSelector(css)).click();
			ExcelReporter.reportStep("Element with css :"+css+" is found and clicked successfully..","SUCCESS");
		} catch (NoSuchElementException e) {
			ExcelReporter.reportStep("Element with css :"+css+"could not found..","FAILURE");
		} catch (WebDriverException exe){
			ExcelReporter.reportStep("Driver could not found !!!","FAILURE");
		} finally{
			takeSnapshot();
		}
	
}

	public void closeApplication() throws IOException{
		
		try {
			driver.quit();
			ExcelReporter.reportStep("The application is closed successfully..","SUCCESS");
		} catch (WebDriverException exe){
			ExcelReporter.reportStep("Driver could not be closed for unknown reason !!!","FAILURE");
		} 	
		
		ExcelReporter.flushWorkbook(testCaseName+"-Run"+dataSet);
}

	
	public void takeSnapshot(){

		try {
			File src = ((TakesScreenshot)driver).getScreenshotAs(OutputType.FILE);
			FileUtils.copyFile(src, new File("..\\reports\\snaps\\snapshot"+ i +".png"));
			i++;
		} catch (IOException ioe) {
			// TODO Auto-generated catch block
			ExcelReporter.reportStep("Unable to copy the file !!!!","FAILURE");
		}
	}
	
}


Script folder
TC001_Login.java

package scripts;

import java.io.IOException;
import java.util.ArrayList;

import org.testng.annotations.Listeners;
import org.testng.annotations.Test;
import atu.testng.reports.listeners.ATUReportsListener;
import atu.testng.reports.listeners.ConfigurationListener;
import atu.testng.reports.listeners.MethodListener;

import project.DataInputProvider;
import project.WrapperMethods;

@Listeners({ ATUReportsListener.class, ConfigurationListener.class, MethodListener.class })
public class TC001_Login {

	@Test
	public void loginMhs() throws IOException {

		
		ArrayList<ArrayList<String>> data = DataInputProvider.getSheet("Login");
				
		for (int i = 0; i < data.size(); i++) {
			
			WrapperMethods wM = new WrapperMethods("MHS Login",i);
			
			// launch the browser
			wM.invokeApplication("firefox", "http://test.jiatro.com/mhs");

			try {
				// enter user name
				wM.enterValueById("land_username", data.get(i).get(0));

				// enter password
				wM.enterValueByName("txtPassword",data.get(i).get(1));

				// click login
				wM.clickByCSS("input[type='image']");
				
				// click logout
				wM.linkClickByText("Logout");
			} catch (Exception e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
			
			// close app
			wM.closeApplication();

		}

	}
}


atu.properties file

#change results directory
atu.reports.dir=C:/Leaf

#change header text
atu.proj.header.text=Selenium Test Reports

#add project/client logo, the image is copied to "HTML_Design_Files/IMG" directory
atu.proj.header.logo=C:/Leaf/Leaf.png

#specify your project description
atu.proj.description=TestLeaf Selenium Test Reports

#An option for the user to set whether screenshots should be taken or not regardless of what the user has logged in the script.
#Setting false for taking screenshots results in faster execution time. This option is best suitable when you use HtmlUnitDriver
atu.reports.takescreenshot=false

#User has the option to choose whether configuration reports should be generated or not
#Available options: true, false
atu.reports.configurationreports=true

#generate excel reports - the first preview of excel reports - with noticeable limitations
#Available options: true, false
atu.reports.excel=false

#when a user logs the step as failed (using LogAs parameter), you can continue execution of the remaining steps using this property
#Available options: true, false
atu.reports.continueExecutionAfterStepFailed = true


#Record test execution
#testmethod: recored execution for every single test method in its own movie file, not yet implemented
#suite: record execution of complete suite in a single movie file
#Available options: suite, none
atu.reports.recordExecution=none


#Maximum number of runs to generate, not yet implemented
atu.reports.setMaxRuns = 100


#generate pdf reports, not yet implemented
atu.reports.pdf=false


