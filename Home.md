package SmartPck;
/*
 * @author Saravanakumar
 */
import java.io.File;
import java.io.IOException;
import java.util.List;
import java.util.regex.Pattern;
import java.util.concurrent.TimeUnit;

import jxl.Sheet;
import jxl.Workbook;

import org.apache.commons.io.FileUtils;
import org.apache.xalan.trace.SelectionEvent;
import org.junit.*;

import static org.junit.Assert.*;

import org.openqa.selenium.*;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.support.ui.FluentWait;
import org.openqa.selenium.support.ui.Select;
import org.openqa.selenium.support.ui.Wait;

import com.google.common.base.Function;

public class SampleTest extends CommonMethods{
	private WebDriver driver;
	private String baseUrl;
	private boolean acceptNextAlert = true;
	private StringBuffer verificationErrors = new StringBuffer();

	@Before
	public void setUp() throws Exception {
		driver = new FirefoxDriver();
		baseUrl = "http://frontend.smartstore.net/en";
		driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
		driver.manage().window().maximize();
	}
    
	@Test
	  public void printCategoriesTest()throws Exception
	  {
	  try {
	  // Get the URL on the browser
	  driver.get(baseUrl);
	 
	  // Get the all the available Categories
	  List<WebElement> allElements = driver.findElements(By.cssSelector(".nav-category"));
	   
	  // Iterate all the elements and print all the available Categories
	  for (WebElement element: allElements) {
	  	String link= element.getText();
	  	System.out.println("Categories are");

	  // Print the Category one by one
	  System.out.println(" "+link);
	  }
	  } catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			}
	  }
	@Test
	public void smartStoreOrderTest() throws NoSuchElementException {
		// Get data from Excel file
		File inputFile=new File("E:\\Automation Testing\\Kovai\\test.xls");
		try {  
			Workbook w=Workbook.getWorkbook(inputFile);
			Sheet sheet=w.getSheet(0);
			String var="";
			String delimiter="^";
			int row=sheet.getRows()-1;
			int column=sheet.getColumns()-1;
			for(int i=1;i<=row;i++){
				for(int j=0;j<=column;j++){	
					var= sheet.getCell(j,i).getContents(); 
					//String[] varArry=var.split("\\^");	
					String[] varArry=mySplit(var,delimiter);
					if(varArry.length>0){
						if("navigateWebpage".equals(varArry[0].toString()) && varArry.length>=1){
							navigateWebpage(driver,varArry[1].toString());
						}else if("clickLink".equals(varArry[0].toString()) && varArry.length>=2){
							clickLink(driver,varArry[1],varArry[2]);
						}else if("typeinEditbox".equals(varArry[0].toString()) && varArry.length>=3){
							typeinEditbox(driver,varArry[1],varArry[2],varArry[3]);
						}else if("Selectoption".equals(varArry[0].toString()) && varArry.length>=2){
							new Select(driver.findElement(By.id("themeName"))).selectByVisibleText(var);
						}else if("Country Selection".equals(varArry[0].toString())){
							countrySelection(driver);
						}	
					}
				}
			}
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

	@After
	public void tearDown() throws Exception {
		driver.quit();
	}

	private boolean isAlertPresent() {
		try {
			driver.switchTo().alert();
			return true;
		} catch (NoAlertPresentException e) {
			return false;
		}
	}
	
	public static void countrySelection(WebDriver driver){
		driver.findElement(By.cssSelector("b")).click();
	    driver.findElement(By.cssSelector("input.select2-input.select2-focused")).clear();
	    driver.findElement(By.cssSelector("input.select2-input.select2-focused")).sendKeys("united states");
		Wait<WebDriver> countryWait = new FluentWait<WebDriver>(driver)
		        .withTimeout(30,TimeUnit.MILLISECONDS)
		        .pollingEvery(5,TimeUnit.MILLISECONDS)
		        .ignoring(NoSuchElementException.class);

		    WebElement countryWE = countryWait.until(new Function<WebDriver, WebElement>() {
		      public WebElement apply(WebDriver driver) {
		        return driver.findElement(By.className("select2-result-label"));
		      }
		    });
		    driver.findElement(By.className("select2-result-label")).click();
	}
	
	public boolean takeSnap(int snap)
	{
		try {
			File scrFile = ((TakesScreenshot)driver).getScreenshotAs(OutputType.FILE);
			FileUtils.copyFile(scrFile, new File("E:\\screenshot"+snap+".png"));
		} catch (IOException e) {

			e.printStackTrace();
		}
		return false;

	}
	
	public static String[] mySplit(String text,String delimiter){
		java.util.List<String> parts = new java.util.ArrayList<String>();

		text+=delimiter;

		for (int i = text.indexOf(delimiter), j=0; i != -1;) {
			parts.add(text.substring(j,i));
			j=i+delimiter.length();
			i = text.indexOf(delimiter,j);
		}

		return parts.toArray(new String[0]);
	}
	
	
}


Application URL Info	Category Selection	Add item from product list under Books Category	Select Another Categories 'Computer'	Select sub Category from Category list	Open the Product detail screen	Navigate to Product	Enter the quantity	Add second item to Basket	Open the Product using related product link navigation	Enter the quantity to add into system	Add item to shopping	Select Basket	Go to Cart	Set the application theme set up	Proceed for Order Check out process	:ogin - Username	Password	Login form submission	Proceed to check out option	Billing Address selection	New shipping address - First Name	Last Name	Address Line 1	Address Line 2	Postal Code	City	Select country	Email Address	Phone Number	Shipment address selection	Select the shipment method selection option	Select the payment selection option	Proceed to Next	Terms & services	Order Creation form	Get Order detail info	Go back to account	Log off App
"navigateWebpage^
http://frontend.smartstore.net/en/"	clickLink^linkText^Books	clickLink^xpath^//div[@id='content-center']/div/div[2]/div[3]/div/div/div/div/article/div[2]/div[3]/a	clickLink^xpath^(//a[contains(text(),'Computer')])[3]	clickLink^cssSelector^img[alt="Picture for category MP3 Player"]	clickLink^xpath^//div[@id='content-center']/div/div[2]/div[3]/div/div/div[2]/div/article/div[2]/h3/a/span	clickLink^id^addtocart_220_AddToCart_EnteredQuantity	typeinEditbox^id^addtocart_220_AddToCart_EnteredQuantity^2	clickLink^linkText^Add to cart	clickLink^xpath^//form[@id='product-details-form']/article/div[3]/div[3]/div/div[2]/div/div/div/div/article/div/h3/a/span	typeinEditbox^id^addtocart_92_AddToCart_EnteredQuantity^3	clickLink^linkText^Add to cart	clickLink^cssSelector^i.icon-caret-down	clickLink^linkText^Go to cart	clickLink^Selectoption^themeName	clickLink^id^checkout	typeinEditbox^id^Username^assaravanakumar1@gmail.com	typeinEditbox^id^Password^fio@123	clickLink^cssSelector^button.btn.login-button	clickLink^id^checkout	clickLink^xpath^//div[@id='content-center']/div/div[2]/div/div[2]/div/div/div/div/div/div/button	typeinEditbox^id^NewAddress_FirstName^Saravanakumar	typeinEditbox^id^NewAddress_LastName^AS	typeinEditbox^id^NewAddress_Address1^Addr line 001	typeinEditbox^id^NewAddress_Address2^Suite M	typeinEditbox^id^NewAddress_ZipPostalCode^867878	typeinEditbox^id^NewAddress_City^City	Country Selection	typeinEditbox^id^NewAddress_Email^assaravanakumar@gnail.com	typeinEditbox^id^NewAddress_PhoneNumber^9884619013	clickLink^xpath^//button[@onclick="$('#nextstep').trigger('click');return false;"]	clickLink^xpath^//button[@onclick="$('#nextstep').trigger('click');return false;"]	clickLink^xpath^//button[@onclick="$('#nextstep').trigger('click');return false;"]	clickLink^xpath^//button[@onclick="$('#nextstep').trigger('click');return false;"]	clickLink^id^termsofservice	clickLink^xpath^//div[@id='content-center']/div/div[2]/div[2]/div/button	clickLink^linkText^Click here for order details.	clickLink^xpath^//div[@id='shopbar-account']/a/span/span[2]/i	clickLink^linkText^Log out

=========================================================================================================================================================================

package poiPck;

import java.io.File;
import java.io.FileInputStream;
import java.util.Iterator;

import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.Row;
import org.apache.poi.xssf.usermodel.XSSFSheet;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import seleniumIde.*;

public class readXcel {
	public static void main(String[] args)
	{
		try
		{
			readXMLData();
		}
		catch (Exception e)
		{
			e.printStackTrace();
		}
	}
	
	
	public static void readXMLData(){
		try
		{
			FileInputStream file = new FileInputStream(new File("C:\\Users\\Shanmugam\\Downloads\\poi-bin-3.10.1-20140818\\poi-3.10.1\\test.xlsx"));
			Ide ide =new Ide();
			
			//Create Workbook instance holding reference to .xlsx file
			XSSFWorkbook workbook = new XSSFWorkbook(file);

			//Get first/desired sheet from the workbook
			XSSFSheet sheet = workbook.getSheetAt(0);

			int rowCount=0;
			//Iterate through each rows one by one
			Iterator<Row> rowIterator = sheet.iterator();
			while (rowIterator.hasNext())
			{
				Row row = rowIterator.next();
				if(rowCount>0){
					String caseId="";
					String steps="";
					String testData="";
					String action="";

					int colCount=0;
					//For each row, iterate through all the columns
					Iterator<Cell> cellIterator = row.cellIterator();
					while (cellIterator.hasNext()){
						Cell cell = cellIterator.next();

						int tempInt=0;
						String tempStr="";
						//Check the cell type and format accordingly
						switch (cell.getCellType()){
						case Cell.CELL_TYPE_NUMERIC:
							tempInt=(int)cell.getNumericCellValue();
							//System.out.print(cell.getNumericCellValue() + "\t");							
							break;
						case Cell.CELL_TYPE_STRING:
							tempStr=(String)cell.getStringCellValue();
							//System.out.print(cell.getStringCellValue() + "\t");
							break;
						}
						
						if(colCount==0){
							caseId=tempStr;
						}else if(colCount==1){
							steps=tempStr;
						}else if(colCount==2){
							testData=tempStr;
						}else if(colCount==3){
							action=tempStr;
						}
						colCount++;
					}
					
					if(action!="" &&"Get".equalsIgnoreCase(action)){						
						//ide.getAction(testData);
					}else if(action!="" &&"Type".equalsIgnoreCase(action)){						
						//ide.typeAction(testData);
					}else if(action!="" &&"Click".equalsIgnoreCase(action)){						
						//ide.clickAction();
					}
					
					//System.out.println(caseId+"---"+steps+"---"+testData+"---"+action);
				}
				rowCount++;
			}
			file.close();
		}
		catch (Exception e)
		{
			e.printStackTrace();
		}
	}
}

==============================================================================================================================================================

package seleniumIde;

import java.io.File;
import java.io.FileInputStream;
import java.util.Iterator;

import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.Row;
import org.apache.poi.xssf.usermodel.XSSFSheet;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

public class TestExcution {

	public static boolean isTestExcution(String excuteCaseId){
		try
		{
			FileInputStream file = new FileInputStream(new File("C:\\Users\\Shanmugam\\Downloads\\poi-bin-3.10.1-20140818\\poi-3.10.1\\test.xlsx"));

			//Create Workbook instance holding reference to .xlsx file
			XSSFWorkbook workbook = new XSSFWorkbook(file);

			//Get first/desired sheet from the workbook
			XSSFSheet sheet = workbook.getSheetAt(1);

			int rowCount=0;
			//Iterate through each rows one by one
			Iterator<Row> rowIterator = sheet.iterator();
			while (rowIterator.hasNext())
			{
				Row row = rowIterator.next();
				if(rowCount>0){
					String testCaseId="";
					String isExcute="";

					int colCount=0;
					//For each row, iterate through all the columns
					Iterator<Cell> cellIterator = row.cellIterator();
					while (cellIterator.hasNext()){
						Cell cell = cellIterator.next();
						if(colCount==2 || colCount==3){
							int tempInt=0;
							String tempStr="";
							//Check the cell type and format accordingly
							switch (cell.getCellType()){
							case Cell.CELL_TYPE_NUMERIC:
								tempInt=(int)cell.getNumericCellValue();
								break;
							case Cell.CELL_TYPE_STRING:
								tempStr=(String)cell.getStringCellValue();
								break;
							}

							if(colCount==2){
								if(tempInt>0){
									testCaseId=String.valueOf(tempInt);
								}else{
									testCaseId=tempStr;
								}
							}else if(colCount==3){
								isExcute=tempStr;
							}
						}
						colCount++;
					}

					if(excuteCaseId.equals(testCaseId)){
						if("Y".equals(isExcute)){
							return true;
						}else{
							return false;
						}
					}
				}
				rowCount++;
			}
			file.close();
		}catch (Exception e){
			e.printStackTrace();
		}
		return false;
	}
}

=================================================================================================================================================

package seleniumIde;

import org.testng.annotations.AfterMethod;
import org.testng.annotations.Test;
import org.testng.annotations.BeforeMethod;
import static org.testng.AssertJUnit.assertEquals;
import java.io.File;
import java.io.FileInputStream;
import java.util.Iterator;
import java.util.concurrent.TimeUnit;

import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.Row;
import org.apache.poi.xssf.usermodel.XSSFSheet;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
import org.openqa.selenium.Alert;
import org.openqa.selenium.By;
import org.openqa.selenium.NoAlertPresentException;
import org.openqa.selenium.NoSuchElementException;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.ie.InternetExplorerDriver;
import org.openqa.selenium.remote.DesiredCapabilities;
import org.testng.Assert;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

@Test
public class Ide {
	private WebDriver driver;
	private String url;
	private String identifyBy, locator, valuetoType; 
	private boolean acceptNextAlert = true;
	private StringBuffer verificationErrors = new StringBuffer();

	@BeforeMethod
	@BeforeTest
	public void setUp() throws Exception {
		//driver = new FirefoxDriver();
		System.setProperty("webdriver.ie.driver", "C://Users//Saran//BOA//IEDriverServer.exe");
		 DesiredCapabilities capab = DesiredCapabilities.internetExplorer();
	        capab.setCapability(
	            InternetExplorerDriver.INTRODUCE_FLAKINESS_BY_IGNORING_SECURITY_DOMAINS,
	            true);
		final WebDriver driver = new InternetExplorerDriver(capab);
		driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
	}

	public void testIde() throws Exception {
		readXMLData();
	} 

	@AfterMethod
	@AfterTest
	public void tearDown() throws Exception {
		driver.quit();
		}
	

	private boolean isElementPresent(By by) {
		try {
			driver.findElement(by);
			return true;
		} catch (NoSuchElementException e) {
			return false;
		}
	}

	private boolean isAlertPresent() {
		try {
			driver.switchTo().alert();
			return true;
		} catch (NoAlertPresentException e) {
			return false;
		}
	}

	private String closeAlertAndGetItsText() {
		try {
			Alert alert = driver.switchTo().alert();
			String alertText = alert.getText();
			if (acceptNextAlert) {
				alert.accept();
			} else {
				alert.dismiss();
			}
			return alertText;
		} finally {
			acceptNextAlert = true;
		}
	}



	public void getAction(String url) throws Exception {
		CommonMethods.navigateWebpage(driver, url);
	}

	public void typeAction(String identifyBy, String locator,String valuetoType) throws Exception {
		CommonMethods.typeinEditbox(driver, identifyBy, locator, valuetoType);
	}

	public void clickAction(String identifyBy, String locator) throws Exception {
		CommonMethods.clickButton(driver, identifyBy, locator);
	}

	public void closeAction(String identifyBy, String locator) throws Exception {
		CommonMethods.clickLink(driver, identifyBy, locator);
	}

	public void readXMLData(){
		try
		{
			FileInputStream file = new FileInputStream(new File("C:\\Users\\Shanmugam\\Downloads\\poi-bin-3.10.1-20140818\\poi-3.10.1\\test.xlsx"));

			//Create Workbook instance holding reference to .xlsx file
			XSSFWorkbook workbook = new XSSFWorkbook(file);

			//Get first/desired sheet from the workbook
			XSSFSheet sheet = workbook.getSheetAt(0);

			int rowCount=0;
			//Iterate through each rows one by one
			Iterator<Row> rowIterator = sheet.iterator();
			while (rowIterator.hasNext())
			{
				Row row = rowIterator.next();
				if(rowCount>0){
					String caseId="";
					String steps="";
					String testData="";
					String action="";
					String objectType="";
					String objectValue="";
					String expectedResult="";

					int colCount=0;
					//For each row, iterate through all the columns
					Iterator<Cell> cellIterator = row.cellIterator();
					while (cellIterator.hasNext()){
						Cell cell = cellIterator.next();

						int tempInt=0;
						String tempStr="";
						//Check the cell type and format accordingly
						switch (cell.getCellType()){
						case Cell.CELL_TYPE_NUMERIC:
							tempInt=(int)cell.getNumericCellValue();
							//System.out.print(cell.getNumericCellValue() + "\t");							
							break;
						case Cell.CELL_TYPE_STRING:
							tempStr=(String)cell.getStringCellValue();
							//System.out.print(cell.getStringCellValue() + "\t");
							break;
						}

						if(colCount==0){
							caseId=tempStr;
						}else if(colCount==1){
							steps=tempStr;
						}else if(colCount==2){
							if(tempInt>0){
								testData=String.valueOf(tempInt);
							}else{
								testData=tempStr;
							}							
						}else if(colCount==3){
							action=tempStr;
						}else if(colCount==4){
							objectType=tempStr;
						}else if(colCount==5){
							objectValue=tempStr;
						}else if(colCount==6){
							expectedResult=tempStr;
						}
						colCount++;
					}

					if(TestExcution.isTestExcution(caseId)){

						if(action!="" &&"Get".equalsIgnoreCase(action)){						
							getAction(testData);
						}else if(action!="" &&"Type".equalsIgnoreCase(action)){						
							typeAction(objectType,objectValue,testData);
						}else if(action!="" &&"Click".equalsIgnoreCase(action)){						
							clickAction(objectType,objectValue);
						}else if(action!="" &&"Close".equalsIgnoreCase(action)){						
							closeAction(objectType,objectValue);
						}
					}
				}
				rowCount++;
			}
			file.close();
		}
		catch (Exception e)
		{
			e.printStackTrace();
		}
	}






}

===================================================================================================================================================

