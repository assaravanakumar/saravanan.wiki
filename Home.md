APACHE POI

SRC

1) PCK
readXcel.java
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

2) PCK 2 - seleniumIde
CommonMethods.java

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

ide.java

package seleniumIde;

import static org.testng.AssertJUnit.assertEquals;
import static org.junit.Assert.fail;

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
import org.testng.Assert;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

public class Ide {
	private WebDriver driver;
	private String url;
	private String identifyBy, locator, valuetoType; 
	private boolean acceptNextAlert = true;
	private StringBuffer verificationErrors = new StringBuffer();

	@BeforeTest
	public void setUp() throws Exception {
		driver = new FirefoxDriver();
		driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
	}

	@Test
	public void testIde() throws Exception {
		readXMLData();
	} 

	@AfterTest
	public void tearDown() throws Exception {
		driver.quit();
		String verificationErrorString = verificationErrors.toString();
		if (!"".equals(verificationErrorString)) {
			fail(verificationErrorString);
		}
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
						//String actual=driver.getTitle();
						//Assert.assertEquals(actual, "");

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

TestExcution.java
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



