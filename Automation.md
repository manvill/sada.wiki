# Handler

/**
 * 
 */
package com.csc.ipos.autotest.framework.webhandler;

//import static org.jboss.arquillian.graphene.Graphene.waitGui;
//import static org.jboss.arquillian.graphene.Graphene.waitModel;
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertTrue;
import static org.testng.Assert.fail;

import java.io.BufferedInputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.PrintWriter;
import java.net.HttpURLConnection;
import java.net.MalformedURLException;
import java.net.URL;
import java.nio.channels.FileChannel;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
//import java.util.ArrayList;
import java.util.Calendar;
import java.util.Date;
import java.util.List;
import java.util.Random;
import java.util.Set;
import java.util.concurrent.TimeUnit;

import org.apache.commons.io.FileUtils;
import org.apache.log4j.Logger;
import org.apache.pdfbox.pdfparser.PDFParser;
import org.apache.pdfbox.pdmodel.PDDocument;
import org.apache.pdfbox.util.PDFTextStripper;
//import org.omg.CORBA.INTERNAL;
import org.openqa.selenium.By;
import org.openqa.selenium.JavascriptExecutor;
import org.openqa.selenium.Keys;
import org.openqa.selenium.NoSuchElementException;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.Point;
import org.openqa.selenium.StaleElementReferenceException;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebDriverException;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.interactions.Actions;
import org.openqa.selenium.internal.Locatable;
import org.openqa.selenium.support.ui.ExpectedCondition;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.Select;
import org.openqa.selenium.support.ui.WebDriverWait;

import autoitx4java.AutoItX;

//import com.csc.ipos.autotest.framework.datahandler.Context;
import com.csc.ipos.autotest.framework.pagefragment.CalendarWidget;
import com.csc.ipos.autotest.framework.reports.data.Screenshot;
import com.csc.ipos.autotest.framework.reports.data.ScreenshotHandler;
import com.csc.ipos.autotest.framework.utils.Directory;
import com.csc.ipos.autotest.framework.utils.DownloadUtil;
import com.csc.ipos.autotest.framework.utils.ParseUtils;
import com.csc.ipos.autotest.framework.utils.PropertiesUtils;
import com.csc.ipos.autotest.framework.verification.RobotUtil;
import com.jacob.com.LibraryLoader;

//import com.jayway.restassured.response.Response;
//import static com.jayway.restassured.RestAssured.given;

/**
 * @author tphan37
 *
 */
public class WebHandler {

	private String folderPath = PropertiesUtils.getConfigValue("screenShotFolder");
	private String isHighlighWebElement = PropertiesUtils.getConfigValue("isHighlighWebElement");
	private String imageFilename = "WebUtils_ScreenCapture_Error_";
	private String pageSourceFilename = "WebUtils_ScreenCapture_Error_";
	private String imageExtension = ".jpg";
	private String pageSourceExtension = ".html";
	private int PageSourceCount = 0;
	private String caseId = "";
	private String currentScreenShot = "";
	private String mainWindowHandlerId = "";
	private int statusCode;
	private String focusElementXpath;

	private long waitTime = 0000;

	private WebDriver webDriver;
	// added by yle5
	public WebDriverWait webDriverWait;
	public long overlayTimeout;
	public long atimeout;
	public WebDriverWait overlayWait; // WebDriverWait with timeout is
										// overlayTimeout

	public static final String DATE_FORMAT = "dd/MM/yyyy";

	static Logger log = Logger.getLogger(WebHandler.class);

	public WebHandler() {

	}

	public WebHandler(WebDriver wd) {
		this.webDriver = wd;

		setWaitTimeout(5);
	}

	/**
	 * @param webDriver
	 *            the webDriver to set
	 */
	/*
	 * public void setWebDriver(WebDriver webDriver) { this.webDriver =
	 * webDriver; setWaitTimeout(5); }
	 */

	public void setWaitTimeout(long timeout) {
		atimeout = timeout;
		if (webDriver != null) {
			// set implicit wait to default 2 seconds
			webDriver.manage().timeouts().implicitlyWait(2, TimeUnit.SECONDS);
			// timeout in SECONDS, get from testng.xml
			webDriverWait = new WebDriverWait(webDriver, timeout);
		}
	}

	public void scrollPageOnTop() {
		((JavascriptExecutor) webDriver).executeScript("window.scrollBy(0, -250)", "");
	}

	public void waitMe(long waitTime) {
		try {
			Thread.sleep(waitTime);
		} catch (InterruptedException e) {
			e.printStackTrace();
		}
	}

	public void goToURL(String value) {
		webDriver.navigate().to(value);
		webDriver.get(value);
	}

	public void clearCookie(String value) {
		webDriver.navigate().to(value);
		webDriver.manage().deleteAllCookies();
	}

	public void deleteLocalStorage() {
		LocalStorage localstorag = new LocalStorage(webDriver);
		localstorag.clearLocalStorage();
	}

	// this is only used when closing the //global-message//button
	public void closeMessage(String target) {
		try {
			WebElement closeButton = webDriver.findElement(getByLocator(target));
			if (closeButton != null)
				closeButton.click();
		} catch (WebDriverException e) {
			log.debug("The message was closed, it does not exist anymore...");
		}
	}

	public void click(String target) {
		try {
			getClickAbleWebElement(target).click();
		} catch (WebDriverException e) {// added by yle5
			// in case there is an overlay
			if ((e.getMessage().contains("Other element would receive the click")
					|| (e.getMessage().contains("Element is not clickable at point"))
					|| e instanceof StaleElementReferenceException)) {
				supperClick(target, 0);
			} else {
				e.printStackTrace();
				throw e;
			}
		}
	}

	public void clickWithIndex(String target, String value) {

		String targetIndex = target + "[" + value + "]";
		click(targetIndex);
	}

	public void ReadPDF(String target, String value) throws Exception {
		WebElement element = getWebElement(target);
		URL TestURL = new URL(element.getAttribute("src"));
		BufferedInputStream TestFile = new BufferedInputStream(TestURL.openStream());
		PDFParser TestPDF = new PDFParser(TestFile);
		TestPDF.parse();
		String TestText = new PDFTextStripper().getText(TestPDF.getPDDocument());
		TestFile.close();
		waitMe(1000);
		assertTrue(TestText.toLowerCase().contains(value.toLowerCase()), "PDF not contain: " + value);
	}

	public WebElement getChildWebElement(WebElement parrent, String target, long i) {
		WebElement option = null;
		if (i < 5 * ((atimeout * 70) / 100)) {// wait until webDriverWaitTimeout
												// SECONDS
			waitMe(200);// wait 200ms
			try {
				option = webDriverWait
						.until(ExpectedConditions.visibilityOf(parrent.findElement(getByLocator(target))));

			} catch (WebDriverException e) {
				// if the element still not exists...
				if (e.getMessage().contains("no such element: Unable to locate element")
						|| e instanceof StaleElementReferenceException) {
					option = getChildWebElement(parrent, target, ++i);
				} else
					throw e;
			}

		} else {
			fail("The Child Element doesn't exit after " + atimeout + "s... Or the element is still stale...");
		}
		return option;
	}

	public List<WebElement> getAListChildWebElement(WebElement parrent, String target, long i) {
		List<WebElement> options = null;
		if (i < 5 * ((atimeout * 70) / 100)) {// wait until webDriverWaitTimeout
												// SECONDS
			waitMe(200);// wait 1000ms
			try {
				options = parrent.findElements(getByLocator(target));
				if (options.size() == 0 || options.equals(null))
					options = getAListChildWebElement(parrent, target, ++i);
				else
					return options;
			} catch (WebDriverException e) {
				// if the overlay still exists...
				if (e.getMessage().contains("no such element: Unable to locate element")
						|| e instanceof StaleElementReferenceException) {
					options = getAListChildWebElement(parrent, target, ++i);
				} else
					throw e;
			}

		} else {
			fail("The Child Element doesn't exit after " + overlayTimeout + "s... Or the element is still stale...");
		}
		return options;
	}

	public void clickElement(WebElement element) {
		try {
			highlightElement(webDriver, element);
			element.click();
			waitMe(5);
		} catch (WebDriverException e) {// added by yle5
			// in case there is an overlay
			if (e.getMessage().contains("Other element would receive the click")
					|| e instanceof StaleElementReferenceException) {
				supperClickElement(element, 0);
			} else {
				e.printStackTrace();
				throw e;
			}
		}
	}

	/**
	 * If there is an overlay or an element was stale, click on the element by i
	 * times until the overlay exits.
	 * 
	 * @param target
	 * @param i
	 *            : counter
	 */

	private void supperClick(String target, long i) {
		if (i < 5 * overlayTimeout) {// wait until webDriverWaitTimeout SECONDS
			waitMe(200);// wait 200ms
			try {
				((JavascriptExecutor) webDriver).executeScript("arguments[0].scrollIntoView();",
						getWebElementNotHighLight(target));
				((JavascriptExecutor) webDriver).executeScript("window.scrollBy(0,-100)");
				getClickAbleWebElement(target).click();
			} catch (WebDriverException e) {
				// if the overlay still exists...
				if (e.getMessage().contains("Other element would receive the click")
						|| e instanceof StaleElementReferenceException) {
					supperClick(target, ++i);
				} else
					throw e;
			}

		} else {
			fail("The overlay doesn't exit after " + overlayTimeout + "s... Or the element is still stale...");
		}
	}

	private void supperClickElement(WebElement target, long i) {
		if (i < 5 * overlayTimeout) {// wait until webDriverWaitTimeout SECONDS
			waitMe(200);// wait 200ms
			try {
				((JavascriptExecutor) webDriver).executeScript("arguments[0].scrollIntoView();", target);
				((JavascriptExecutor) webDriver).executeScript("window.scrollBy(0,-100)");
				highlightElement(webDriver, target);
				target.click();
			} catch (WebDriverException e) {
				// if the overlay still exists...
				if (e.getMessage().contains("Other element would receive the click")
						|| e instanceof StaleElementReferenceException) {
					supperClickElement(target, ++i);
				} else
					throw e;
			}

		} else {
			fail("The overlay doesn't exit after " + overlayTimeout + "s... Or the element is still stale...");
		}
	}

	public void clickAndWait(String target, String value) {
		// guardHttp(getWebElement(target)).click();

		click(target);
		if (!value.isEmpty()) {
			long waitT = 0;
			try {
				waitT = Long.parseLong(value);
				log.info("System is relaxing in " + waitT + " seconds");
				waitMe(waitT * 1000);
			} catch (NumberFormatException e) {
				waitMe(waitTime);
			}
		} else {
			log.info("System is relaxing in " + waitTime + " mili-seconds");
			waitMe(waitTime);
		}
	}

	public void clickIfElementExist(String target, String value) {
		// guardHttp(getWebElement(target)).click();
		if (value.equalsIgnoreCase(""))
			value = "1";
		if (checkForAWebElementVisible(getByLocator(target), Long.parseLong(value)))
			click(target);
		else
			log.info("No action require for this");
	}

	public void clicksaveafterfail(String target, String value) {
		// guardHttp(getWebElement(target)).click();
		WebDriverWait wait = new WebDriverWait(webDriver, 2);
		wait.until(ExpectedConditions.invisibilityOfElementLocated(getByLocator(target)));
		if (value.equalsIgnoreCase(""))
			value = "1";
		if (checkForAWebElementVisible(getByLocator(target), Long.parseLong(value))) {
			wait.until(ExpectedConditions
					.invisibilityOfElementLocated(getByLocator("xpath:://*[@ng-click=\"dialog.hide()\"]")));
			click(target);
			wait.until(ExpectedConditions
					.visibilityOfElementLocated(getByLocator("xpath:://*[@ng-click=\"dialog.hide()\"]")));
		} else
			log.info("No action require for this");
	}

	public void clickAndNewElementAppear(String target) {
		String[] targets = target.split("::::");
		String listxpath = "";
		String buttonxpath = "";
		int firstEqualSignIndex = targets[0].indexOf("=");
		if (targets[0].substring(0, firstEqualSignIndex).equalsIgnoreCase("button"))
			buttonxpath = targets[0].substring(firstEqualSignIndex + 1);
		// click(buttonxpath);
		firstEqualSignIndex = targets[1].indexOf("=");
		if (targets[1].substring(0, firstEqualSignIndex).equalsIgnoreCase("NewEle"))
			listxpath = targets[1].substring(firstEqualSignIndex + 1);

		click(buttonxpath);
		if (!checkForAWebElementExist(getByLocator(listxpath)))
			clickUntilNewElementAppear(buttonxpath, listxpath, 0);
	}

	public void clickWithIndexAndNewElementAppear(String target, String value) {
		String[] targets = target.split("::::");
		String listxpath = "";
		String buttonxpath = "";
		int firstEqualSignIndex = targets[0].indexOf("=");
		if (targets[0].substring(0, firstEqualSignIndex).equalsIgnoreCase("button"))
			buttonxpath = targets[0].substring(firstEqualSignIndex + 1) + "[" + value + "]";
		// click(buttonxpath);
		firstEqualSignIndex = targets[1].indexOf("=");
		if (targets[1].substring(0, firstEqualSignIndex).equalsIgnoreCase("NewEle"))
			listxpath = targets[1].substring(firstEqualSignIndex + 1);

		click(buttonxpath);
		if (!checkForAWebElementExist(getByLocator(listxpath)))
			clickUntilNewElementAppear(buttonxpath, listxpath, 0);
	}

	public void clickUntilNewElementAppear(String button, String list, long i) {
		if (i < 1 * overlayTimeout * 2) {// wait until webDriverWaitTimeout
											// SECONDS

			click(button);
			// waitMe(3000);// wait 200ms
			if (!checkForAWebElementExist(getByLocator(list)))
				clickUntilNewElementAppear(button, list, i += 4);
		} else {
			fail("The List doesn't exit after " + overlayTimeout + "s... Or the Dropdown List is still stale...");
		}
	}

	public void underwriterworkspace(String target, String value) {
		// List<String> BClist = new ArrayList<String>();
		String[] targets = target.split("::::");
		int firstEqualSignIndex = targets[0].indexOf("=");

		if (targets[0].substring(0, firstEqualSignIndex).equalsIgnoreCase("BCrequest")) {
			String xpathBCname = targets[0].substring(firstEqualSignIndex + 1);
			try {
				// for loop use to click the plus button until meet the require
				// BCname
				for (int i = 0; i < 1;) {
					WebElement BCname = getWebElement(xpathBCname);
					String BCrequest = BCname.getText();
					if (BCrequest.equalsIgnoreCase(value)) {
						firstEqualSignIndex = targets[1].indexOf("=");
						if (targets[1].substring(0, firstEqualSignIndex).equalsIgnoreCase("clickPlus")) {
							// BClist.add(BCrequest);
							click(targets[1].substring(firstEqualSignIndex + 1));
							// wait until the BCname was drop down
							waitUntilElementWithValueInvisible(xpathBCname, BCrequest);
							// waitMe(5000);
							break;
						}
					} else {
						// BClist.add(BCrequest);
						firstEqualSignIndex = targets[1].indexOf("=");
						if (targets[1].substring(0, firstEqualSignIndex).equalsIgnoreCase("clickPlus")) {
							click(targets[1].substring(firstEqualSignIndex + 1));
							// wait until the BCname was drop down
							// waitUntilElementWithValueInvisible(xpathBCname,BCrequest);
							// waitMe(5000);
						}
					}
				}
			} catch (WebDriverException e) {
				log.debug("No: " + value + " was found");
			}
		}

	}

	public static String jvmBitVersion() {

		return System.getProperty("sun.arch.data.model");

	}

	public void uploadfile(String target, String value) {
		File f = new File(System.getProperty("user.dir") + "\\uploadFile\\" + value);
		if (f.exists() && !f.isDirectory()) {
			String jacobDllVersionToUse;
			if (jvmBitVersion().contains("32")) {
				jacobDllVersionToUse = "jacob-1.18-x86.dll";
			} else {
				jacobDllVersionToUse = "jacob-1.18-x64.dll";
			}
			File file = new File("lib", jacobDllVersionToUse); // path to the
																// jacob dll
			System.setProperty(LibraryLoader.JACOB_DLL_PATH, file.getAbsolutePath());

			AutoItX x = new AutoItX();
			x.winWait("Open", "", 10);
			// x.controlFocus("Open", "", "Edit1");
			// x.sleep(2000);
			// x.ControlSetText("Open", "", "Edit1",
			// System.getProperty("user.dir") + "\\uploadFile\\" + value);
			x.controlClick("Open", "", "Button2");
			x.sleep(2000);
			getWebElementNotVisible(target).sendKeys(System.getProperty("user.dir") + "\\uploadFile\\" + value);
		} else
			fail("No File Name: " + value + " Exist in " + System.getProperty("user.dir") + "\\uploadFile\\");
	}

	public void enableAnElement(String target) {
		WebElement element = getWebElementNotVisible(target);
		((JavascriptExecutor) webDriver).executeScript("arguments[0].removeAttribute('disabled')", element);
	}

	public void type(String target, String value) {
		try {
			WebElement webElement = getClickAbleWebElement(target);
			webElement.clear();
			if (value.equals("#Random")) {
				value = new java.text.SimpleDateFormat("ddMMyyyyHHmmss").format(new java.util.Date());
				webElement.sendKeys(value);
				checkInputValue(target, value);
			} else if (value.equals("#RandomEngineNumber")) {
				Random r = new Random();
				int Low = 1000;
				int High = 9000;
				int Result = r.nextInt(High - Low) + Low;
				value = Integer.toString(Result);
				webElement.sendKeys(value);
				checkInputValue(target, value);
			} else {
				webElement.sendKeys(value);
				// ((JavascriptExecutor)
				// webDriver).executeScript("arguments[0].setAttribute('type','"+value+
				// "');", webElement);
				checkInputValue(target, value);
			}

		} catch (AssertionError e) {
			if (e.getMessage().contains("Cannot Input Value"))
				supperType(target, value, 0);
		} catch (WebDriverException e) {
			// if the overlay still exists...
			if (e.getMessage().contains("Other element would receive the click")
					|| e.getMessage().contains("Cannot Input Value") || e instanceof StaleElementReferenceException) {
				supperType(target, value, 0);
			} else
				throw e;
		}
	}

	public void typeWithIndex(String target, String value) {
		String values[] = value.split(":index:");
		String targetIndex = target + "[" + values[0] + "]";
		type(targetIndex, values[1]);
	}

	public void typeElement(WebElement webElement, String value) {
		try {
			webElement.clear();
			if (value.equals("#Random")) {
				String timeStamp = new java.text.SimpleDateFormat("ddMMyyyyHHmmss").format(new java.util.Date());
				webElement.sendKeys("ABC" + timeStamp);
			} else if (value.equals("#RandomEngineNumber")) {
				Random r = new Random();
				int Low = 1000;
				int High = 9000;
				int Result = r.nextInt(High - Low) + Low;
				String sum = Integer.toString(Result);
				webElement.sendKeys(sum);

			} else
				webElement.sendKeys(value);

		} catch (WebDriverException e) {
			// if the overlay still exists...
			if (e.getMessage().contains("Other element would receive the click")
					|| e instanceof StaleElementReferenceException) {
				supperTypeElement(webElement, value, 0);
			} else
				throw e;
		}
	}

	public void typeNotClean(String target, String value) {
		try {
			WebElement webElement = getClickAbleWebElement(target);
			webElement.sendKeys(value);
			checkInputValue(target, value);
		} catch (WebDriverException e) {
			throw e;
		}

	}

	public void DownloadFile(String target, String foldername) throws IOException {
		click(target);
		waitMe(2000);
		assertTrue(isFileDownloaded(
				System.getProperty("user.dir") + "\\"
						+ (Directory.RUNDir + "\\PDF").substring(2, (Directory.RUNDir + "\\PDF").length()),
				foldername, 0), "The File doesn't download after " + 30 + "s");
	}

	public boolean isFileDownloaded(String downloadPath, String foldername, long i) throws IOException {
		if (i < 1 * 30) {// wait until webDriverWaitTimeout SECONDS
			waitMe(1000);
			// try{
			File dir = new File(downloadPath);
			File[] dir_contents = dir.listFiles();
			for (File file : dir_contents)
				if (file.isFile()) {
					MovefilePDFTonewFolder(foldername);
					return true;
				}
			return isFileDownloaded(System.getProperty("user.dir") + "\\"
					+ Directory.RUNDir.substring(2, (Directory.RUNDir.length())) + "\\PDF", foldername, ++i);
		} else {
			MovefilePDFTonewFolder(foldername);
			return false;
		}
	}

	public void MovefilePDFTonewFolder(String newfolder) throws IOException {
		boolean check = false;
		File sourceFolder = new File(System.getProperty("user.dir") + "\\"
				+ Directory.RUNDir.substring(2, (Directory.RUNDir.length())) + "\\PDF");
		File destinationfolder = new File(System.getProperty("user.dir") + "\\"
				+ Directory.RUNDir.substring(2, (Directory.RUNDir.length())) + "\\PDF" + "\\" + newfolder);
		if (!destinationfolder.exists())
			destinationfolder.mkdir();

		File destinationfile = new File(
				System.getProperty("user.dir") + "\\" + Directory.RUNDir.substring(2, (Directory.RUNDir.length()))
						+ "\\PDF" + "\\" + newfolder + "\\" + newfolder + ".pdf");
		File[] sourceFile = sourceFolder.listFiles();

		FileChannel sourceChannel = null;
		FileChannel targetChannel = null;
		try {
			for (File file : sourceFile) {
				if (file.isFile()) {
					sourceChannel = new FileInputStream(file).getChannel();
					targetChannel = new FileOutputStream(destinationfile).getChannel();
					targetChannel.transferFrom(sourceChannel, 0, sourceChannel.size());
					check = true;
				}
			}
			assertTrue(check, "No PDF was Found");
		} finally {
			targetChannel.close();
			sourceChannel.close();
			for (File file : sourceFolder.listFiles())
				if (!file.isDirectory())
					file.delete();
		}

	}

	public boolean ReadPDFAfterDownload(String value) {
		// MovefilePDFTonewFolder(value);
		String foldername = "";
		String verifycontent = "";
		String[] values = value.split("##");
		for (String prefix : values) {
			int firstEqualSignIndex = prefix.indexOf("=");
			if (prefix.substring(0, firstEqualSignIndex).toLowerCase().equalsIgnoreCase("foldername"))
				foldername = prefix.substring(firstEqualSignIndex + 1);

			if (prefix.substring(0, firstEqualSignIndex).toLowerCase().equalsIgnoreCase("verifycontent"))
				verifycontent = prefix.substring(firstEqualSignIndex + 1);

		}
		if (foldername.equalsIgnoreCase(""))
			fail("There is no prefix foldername");
		else if (verifycontent.equalsIgnoreCase(""))
			fail("There is no prefix verifycontent");

		File file = new File(System.getProperty("user.dir") + "\\"
				+ Directory.RUNDir.substring(2, (Directory.RUNDir.length())) + "\\PDF" + "\\" + foldername);
		if (file.isDirectory()) {
			File[] pdffile = file.listFiles();
			try {
				PDDocument doc = PDDocument.load(pdffile[0]);
				String text = new PDFTextStripper().getText(doc);
				doc.close();
				if (text.toLowerCase().contains(verifycontent.toLowerCase()))
					return true;
				else
					return false;
			} catch (Exception e) {
				return false;
				// e.printStackTrace();
			}
		} else {
			try {
				PDDocument doc = PDDocument.load(file);
				String text = new PDFTextStripper().getText(doc);
				doc.close();
				if (text.toLowerCase().contains(verifycontent.toLowerCase()))
					return true;
				else
					return false;
			} catch (Exception e) {
				return false;
				// e.printStackTrace();
			}
		}
		// return false;
	}

	private void supperType(String target, String value, long i) {
		if (i < 5 * overlayTimeout) {// wait until webDriverWaitTimeout SECONDS
			waitMe(200);// wait 200ms
			try {
				WebElement webElement = getClickAbleWebElement(target);
				webElement.clear();
				webElement.sendKeys(value);
				checkInputValue(target, value);
			} catch (AssertionError e) {
				if (e.getMessage().contains("Cannot Input Value"))
					supperType(target, value, ++i);
			} catch (WebDriverException e) {
				// if the overlay still exists...
				if (e.getMessage().contains("Other element would receive the click")
						|| e.getMessage().contains("Cannot Input Value")
						|| e instanceof StaleElementReferenceException) {
					supperType(target, value, ++i);
				} else
					throw e;
			}

		} else {
			fail("The overlay doesn't exit after " + overlayTimeout + "s... Or the element is still stale...");
		}
	}

	private void supperTypeElement(WebElement webElement, String value, long i) {
		if (i < 5 * overlayTimeout) {// wait until webDriverWaitTimeout SECONDS
			waitMe(200);// wait 200ms
			try {

				webElement.sendKeys(value);
			} catch (WebDriverException e) {
				// if the overlay still exists...
				if (e.getMessage().contains("Other element would receive the click")
						|| e instanceof StaleElementReferenceException) {
					supperTypeElement(webElement, value, ++i);
				} else
					throw e;
			}

		} else {
			fail("The overlay doesn't exit after " + overlayTimeout + "s... Or the element is still stale...");
		}
	}

	public void setCalendar(String target, String value) {
		SimpleDateFormat sdf = new SimpleDateFormat(WebHandler.DATE_FORMAT);
		Calendar cal = Calendar.getInstance();
		if ("today".equalsIgnoreCase(value)) {// in case get today date
			value = sdf.format(cal.getTime());
		} else if (value != null && value.matches("-[0-9]M")) { // for example:
																// -6M :means
																// back 6
																// months.
			int backMonth = Integer.valueOf(value.substring(0, 2));
			cal.add(Calendar.MONTH, backMonth);
			value = sdf.format(cal.getTime());
		}

		int numberOfTrying = 10;

		/* for long time try to click sometime */
		// tryToClick(getByLocator(target));
		// clickAndWait(target);
		click(target);

		CalendarWidget calendar;
		for (int i = 0; i < numberOfTrying; i++) {
			calendar = new CalendarWidget(this);
			try {
				calendar.setDate(value);
				break; // break out of loop
			} catch (Exception e) {

				waitMe(1000);// need to sleep for the calendar to be active
								// again
				log.debug("Start click calendar again");
				click(target);
				log.debug(e);
			}
		}
	}

	/**
	 * This method is to check whether the calendar does not allow to input the
	 * future date
	 * 
	 * @param target
	 * @param value
	 */
	public void checkInputValue(String target, String value) {
		WebElement element = getWebElement(target);
		assertTrue(
				element.getAttribute("value") != ""
						&& element.getAttribute("value").replace(" ", "").replaceAll("[^a-zA-Z0-9\\s]", "")
								.contains(value.replace(" ", "").replaceAll("[^a-zA-Z0-9\\s]", "")),
				"Cannot Input Value Real input: " + element.getAttribute("value") + "; " + "Expected input: " + value);
	}

	public boolean checkDefaultSelect(String target, String value) {
		WebElement element = getWebElement(target);
		if (element.getText() != "" && element.getText().toLowerCase().equalsIgnoreCase(value.toLowerCase()))
			return true;
		else
			return false;
	}

	public boolean checkDefaultSliderSelected(String target, String value) {
		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (value.toLowerCase().equalsIgnoreCase(option.getText().toLowerCase().trim())) {
				if (waitForAWebElementClickable(option)) {
					if (option.getAttribute("class").toLowerCase().contains("selected")) {
						highlightElement(webDriver, option);
						return true;
					}
				} else
					return false;
			}
		}
		return false;
	}

	public boolean checkSliebarValue(String target, String value) {
		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (value.toLowerCase().equalsIgnoreCase(option.getText().toLowerCase().trim())) {
				if (waitForAWebElementClickable(option)) {
					if (option.getAttribute("class").toLowerCase().contains("after")) {
						highlightElement(webDriver, option);
						return true;
					}
				} else
					return false;
			}
		}
		return false;
	}

	public boolean checkSliderisYes(String target, String value) {
		WebElement option = getWebElementNotVisible(target);
		if ("Yes".equalsIgnoreCase(value)) {
			if (waitForAWebElementClickable(option)) {
				if (option.getAttribute("class").toLowerCase().contains("after")) {
					highlightElement(webDriver, option);
					return true;
				}
			} else
				return false;
		}
		return false;
	}

	public boolean checkSliderisNo(String target, String value) {
		WebElement option = getWebElementNotVisible(target);
		if ("Yes".equalsIgnoreCase(value)) {
			if (waitForAWebElementClickable(option)) {
				if (option.getAttribute("class").toLowerCase().contains("after")) {
					highlightElement(webDriver, option);
					return true;
				}
			} else
				return false;
		}
		return false;
	}

	public boolean checkSwitchIsSelected(String target, String value) {
		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (value.toLowerCase().equalsIgnoreCase(option.getText().toLowerCase().trim())) {
				if (waitForAWebElementClickable(option)) {
					if (option.getAttribute("class").toLowerCase().contains("selected")) {
						highlightElement(webDriver, option);
						return true;
					}
				} else
					return false;
			}
		}
		return false;
	}

	public boolean checkDateTimeDisable(String target, String value) {
		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (value.toLowerCase().equalsIgnoreCase(option.getText().toLowerCase().trim())) {
				if (waitForAWebElementClickable(option)) {
					if (option.getAttribute("class").toLowerCase().contains("disabled")) {
						highlightElement(webDriver, option);
						return true;
					}
				} else
					return false;
			}
		}
		return false;
	}

	public boolean VerifyElementDisable(String target, String value) {
		WebElement option = getWebElement(target);
		if ("Yes".equalsIgnoreCase(value)) {
			if (option.getAttribute("class").toLowerCase().contains("disabled")) {
				return true;
			} else
				return false;
		}
		return false;
	}

	public boolean VerifyCheckBoxIsChecked(String target, String value) {
		WebElement option = getWebElement(target);
		if (option.getAttribute("class").toLowerCase().contains("checked")) {
			return true;
		} else
			return false;
	}

	public boolean VerifyCheckBoxIsCheckedWithIndex(String target, String value) {
		String targetIndex = target + "[" + value + "]";
		WebElement option = getWebElement(targetIndex);
		if (option.getAttribute("class").toLowerCase().contains("checked")) {
			highlightElement(webDriver, option);
			return true;
		} else
			return false;
	}

	public void checkCalendar(String target, String value) {
		Date dateValue = new Date();
		Date currentDate = new Date();
		SimpleDateFormat sdf = new SimpleDateFormat(WebHandler.DATE_FORMAT);
		try {
			dateValue = sdf.parse(value);
		} catch (ParseException e1) {
			log.debug("Please enter date in dd/MM/yyyy format");
		}
		click(target);
		CalendarWidget calendar = new CalendarWidget(this);
		try {
			calendar.setDate(value);
		} catch (Exception e) {
			assertTrue(currentDate.before(dateValue));
		}
	}

	public void select(String target, String value) {
		Select select = new Select(getWebElement(target));
		try {
			select.selectByVisibleText(value);
		} catch (NoSuchElementException e) {
			try {
				select.selectByVisibleText(value.toUpperCase());
			} catch (NoSuchElementException ee) {
				select.selectByVisibleText(value.toLowerCase());
			}
		}
	}

	public void selectAnItem(String target, String value) {
		boolean check = false;
		try {
			List<WebElement> options = getListWebElement(target);
			for (WebElement option : options) {
				if (value.toLowerCase().trim().equalsIgnoreCase(option.getText().toLowerCase().trim())) {
					if (waitForAWebElementClickable(option)) {
						clickElement(option);
						check = true;
						return;
					} else
						assertTrue(check, "Element can not be select cause' it not visible");
				}
			}
			assertTrue(check, "There are: " + options.size() + " Elements however there is no Element:" + value
					+ " Was Found To Select");
		} catch (AssertionError e) {

			if (e.getMessage().contains("Elements however there is no Element")
					|| e.getMessage().contains("Element can not be select cause' it not visible")) {
				if (checkForAWebElementVisible(getByLocator("xpath:://div[@id=\"append-items\"]"), 1)) {
					waitMe(5000);
					click("xpath:://div[@class=\"md-select-Style md-select md-select-label\"]");
				} else if (checkForAWebElementVisible(getByLocator("xpath:://div[@ng-click=\"close()\"]"), 1)) {
					click("xpath:://div[@ng-click=\"close()\"]");
				}
			}
			throw e;
		}
	}

	public boolean checkDropdownValueExist(String target, String value) {
		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (value.toLowerCase().trim().equalsIgnoreCase(option.getText().toLowerCase().trim())) {
				return true;
			}
		}
		return false;
	}

	public boolean checkDropdownSize(String target, String value) {
		List<WebElement> options = getListWebElement(target);
		if (!value.equals(options.size())) {
			return false;
		}
		return true;
	}

	public boolean checkDropdownValueNotExist(String target, String value) {
		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (!value.toLowerCase().equalsIgnoreCase(option.getText().toLowerCase().trim())) {
				return true;
			}
		}
		return false;
	}

	public void selectCheckBox(String target, String value) {
		boolean check = false;

		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (value.toLowerCase().trim().equalsIgnoreCase(option.getText().toLowerCase().trim())
					&& !option.getText().toLowerCase().trim().equalsIgnoreCase("")) {
				if (waitForAWebElementClickable(option)) {
					for (int i = 0; i < 10; i++) {// wait until
													// webDriverWaitTimeout
													// SECONDS
						waitMe(500);// wait 200ms
						if (!option.getAttribute("class").contains("checked")) {
							clickElement(option);
						} else {
							check = true;
							break;
						}
					}
					assertTrue(option.getAttribute("class").contains("checked"),
							"Checkbox cannot be clicked after 10 times");
				}
			}
		}
		assertTrue(check, "There are: " + options.size() + " Elements however there is no Element: " + value
				+ " Was Found To Select");

	}

	public void selectElementValueWithChildButton(String target, String value) {
		boolean check = false;

		String[] targets = target.split("::::");
		List<WebElement> parrents = getListWebElement(targets[0]);
		for (WebElement parrent : parrents) {
			if (parrent.getText().toLowerCase().trim().contains(value.toLowerCase())
					&& !parrent.getText().toLowerCase().trim().equalsIgnoreCase("")) {
				WebElement option = getChildWebElement(parrent, targets[1], 0);
				if (waitForAWebElementClickable(option)) {
					clickElement(option);
					check = true;
				} else
					assertTrue(check, "Element can not be click");
			}
		}
		assertTrue(check, "There are: " + parrents.size() + " Elements but there is no Element With Value: " + value
				+ " Was Found");
	}

	public void slideBar(String target, String value) {
		try {
			WebElement slider = getClickAbleWebElement(target);
			highlightElement(webDriver, slider);
			Actions move = new Actions(webDriver);
			move.moveToElement(slider).clickAndHold().moveByOffset(2, 0).release().perform();
			log.info("System is relaxing in " + waitTime + " mili-seconds");
			waitMe(waitTime);
		} catch (WebDriverException e) {
			e.printStackTrace();
			throw e;
		}
	}

	public boolean checkExistandEnable(WebElement element) {
		if (element.isDisplayed())
			return true;
		else if (element.isEnabled())
			return true;
		else
			return false;
	}

	public void verifyElementExit(WebElement element) {
		assertTrue(checkExistandEnable(element), "Element didn't Exist or Enable on screen");
	}

	public void selectValueFromList(String target, String value) {
		WebElement searchValue = getClickAbleWebElement(target);
		searchValue.sendKeys(value);
		searchValue.sendKeys(Keys.ENTER);
	}

	public void focusOnElementHasText(String value) {
		focusElementXpath = "//*[text()=\"" + value + "\"]";
	}

	public void clickOnFocusedElement() {
		WebElement focusedElement = webDriverWait
				.until(ExpectedConditions.elementToBeClickable((By.xpath(focusElementXpath))));
		focusedElement.click();
	}

	public void check(String target, String value) {

		WebElement element = overlayWait.until(ExpectedConditions.visibilityOfElementLocated(getByLocator(target)));
		if (element.getText() != null && element.getText().isEmpty()) {// fix
																		// issue:
																		// expected
																		// [Validated
																		// successfully]
																		// but
																		// found
																		// []
			overlayWait.until(ExpectedConditions.textToBePresentInElementLocated(getByLocator(target), value));
		}
		String targetText = element.getText();
		assertEquals(targetText, value);
	}

	public boolean checkContentMessage(String target, String value) {

		WebElement element = getWebElement(target);
		((JavascriptExecutor) webDriver).executeScript("arguments[0].scrollIntoView();", element);
		if (!element.getText().toLowerCase().trim().contains(value.toLowerCase().trim())) {

			return false;
		}

		return true;
	}

	public boolean checkStatusSubmitMessage(String target, String value) {

		WebElement element = getWebElement(target);

		if (!element.getText().toLowerCase().equalsIgnoreCase("Submitted")
				|| !element.getText().toLowerCase().equalsIgnoreCase("Submitting")) {

			return false;
		}

		return true;
	}

	public boolean checkContentPopUpMessage(String target, String value) {
		// webDriverWait.until(ExpectedConditions.textToBePresentInElement(getByLocator(target),
		// value));
		WebElement element = getWebElement(target);

		if (!element.getText().toLowerCase().contains(value.toLowerCase())) {

			return false;
		}

		return true;
	}

	public boolean checkBCnumber(String target, String value) {
		// webDriverWait.until(ExpectedConditions.textToBePresentInElement(getByLocator(target),
		// value));
		WebElement element = getWebElement(target);

		if (!element.getText().toLowerCase().equalsIgnoreCase(value.toLowerCase())) {

			return false;
		}

		return true;
	}

	public boolean checkBCnumberNotExist(String target, String value) {
		// webDriverWait.until(ExpectedConditions.textToBePresentInElement(getByLocator(target),
		// value));
		WebElement element = getWebElement(target);

		if (element.getText().toLowerCase().equalsIgnoreCase(value.toLowerCase())) {

			return false;
		}

		return true;
	}

	public boolean CheckSubmissionMessage(String target, String value) {
		// webDriverWait.until(ExpectedConditions.textToBePresentInElement(getByLocator(target),
		// value));
		WebElement element = getWebElement(target);

		if (!element.getText().toLowerCase().replaceAll("[^a-zA-Z0-9\\s]", "").trim()
				.contains(value.toLowerCase().replaceAll("[^a-zA-Z0-9\\s]", "").trim())) {

			return false;
		}

		return true;
	}

	public boolean checkTextboxContent(String target, String value) {
		// webDriverWait.until(ExpectedConditions.textToBePresentInElement(getByLocator(target),
		// value));
		WebElement element = getWebElement(target);

		if (element.getAttribute("value").trim().equals(null)) {
			return false;
		}
		return true;

	}

	public boolean checkContentDoublePopUpMessage(String target, String value) {
		// webDriverWait.until(ExpectedConditions.textToBePresentInElement(getByLocator(target),
		// value));
		// WebDriverWait wait = new WebDriverWait(webDriver, 600);
		webDriverWait.until(ExpectedConditions.textToBePresentInElementLocated(getByLocator(target), value));
		WebElement element = getWebElement(target);
		if (!element.getText().toLowerCase().contains(value.toLowerCase())) {

			return false;
		}

		return true;
	}

	/**
	 * Check whether a given element is empty
	 * 
	 * @param target
	 */
	public void checkEmpty(String target, String value) {
		WebElement givenElement = getPresentedWebElement(target);

		try {
			if ("Yes".equalsIgnoreCase(value)) {
				assertTrue(givenElement.getText() == null || givenElement.getText().isEmpty());
			}
		} catch (Exception e) {

		}

	}

	public boolean checkAmounttoPay(String target, String value) {
		String[] targets = target.split("::::");
		String[] values = target.split("::");
		WebElement element1 = getWebElement(targets[0]);
		WebElement element2 = getWebElement(targets[1]);
		double Exchangerate = Double.parseDouble(values[1]);
		if ("Yes".equalsIgnoreCase(values[0])) {
			double text2 = Double.parseDouble(element1.getAttribute("value"));
			if (element2.getAttribute("value").equals(text2 / Exchangerate)) {
				return true;
			}
			return true;
		}
		return false;

	}

	public boolean checkElementisEmpty(String target, String value) {
		WebElement element = getWebElement(target);
		if ("Yes".equalsIgnoreCase(value)) {
			assertTrue(element.getAttribute("value") == null || element.getAttribute("value").isEmpty());
			return true;
		} else
			return false;

	}

	/**
	 * Check whether a given element is disabled
	 * 
	 * @param target
	 */
	public void checkDisabled(String target) {
		WebElement givenElement = getWebElement(target);
		assertTrue(!givenElement.isEnabled());
	}

	public void checkEnable(String target) {
		WebElement givenElement = getWebElement(target);
		assertTrue(givenElement.isEnabled());
	}

	/**
	 * Check whether a given button is allow cursor in attribute or not
	 * 
	 * @param target
	 */

	public boolean checkButtonDisable(String target, String value) {
		WebElement givenElement = getWebElement(target);
		String values[] = value.split("##");
		if (givenElement.getAttribute(values[0].toLowerCase()).contains(values[1].toLowerCase()))
			return true;
		else
			return false;
	}

	public boolean checkSliderOptionButtonDisable(String target, String value) {
		String values[] = value.split("##");
		WebElement afterclick = null;
		List<WebElement> options = getListWebElement(target);
		for (WebElement option : options) {
			if (!option.getAttribute(values[0].toLowerCase()).contains(values[1].toLowerCase())) {
				if (waitForAWebElementClickable(option)) {
					clickElement(option);
					afterclick = option;
				}
			}
		}
		if (!afterclick.getAttribute(values[0].toLowerCase()).contains(values[1].toLowerCase()))
			return true;
		else
			return false;
	}

	/**
	 * Check whether a given target is absent.
	 * 
	 * @param target
	 */
	public void checkStaleness(String target) {
		assertTrue(webDriverWait.until(ExpectedConditions.invisibilityOfElementLocated(getByLocator(target))));
	}

	private WebElement getPresentedWebElement(String target) {
		return webDriverWait.until(ExpectedConditions.presenceOfElementLocated(getByLocator(target)));
	}

	public void checkScreen(String value) {
		// if takeScreenShot be set, BaseTest will handle to capture screenshot
		// for this action
		/*
		 * if(!Directory.takeScreenshot){ captureScreenshot(null,
		 * "Capture screenshot for screen" + value); }
		 */
		// clean &nbsp; -NO-BREAK SPACE- before compare ...
		String title = webDriver.getTitle().replaceAll("\u00a0", " ");
		assertEquals(title, value);
	}

	public void checkElementVisible(String target, String value) {
		// WebDriverWait wait = new WebDriverWait(webDriver,300);
		try {
			if ("Yes".equalsIgnoreCase(value)) {
				webDriverWait.until(ExpectedConditions.elementToBeClickable(getByLocator(target)));
			}
		} catch (Exception e) {

		}
		// waitMe(5000);
	}

	public void checkExist(String target, String value) {
		boolean bIsExist = waitForAWebElementVisible(getByLocator(target));

		if (!bIsExist) {
			screenshotCurrentPage(webDriver, "ElementDontExist", "Element: " + target + " doesn't visisble.");
		}

		assertTrue(bIsExist, "Element " + target + " didn't exist on screen");
	}

	/**
	 * Get the By object from target
	 */
	public By getByLocator(String target) {
		String[] targets = target.split("::");

		return ParseUtils.getByLocatorByString(targets[0], "(" + target.replace(targets[0] + "::", "") + ")");
	}

	/**
	 * Get the WebElement object from target
	 */
	public WebElement getWebElement(String target) {
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);
		WebElement element = webDriverWait.until(ExpectedConditions.visibilityOfElementLocated(getByLocator(target)));
		highlightElement(webDriver, element);
		return element;
	}

	public List<WebElement> getListWebElement(String target) {
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);
		List<WebElement> element = webDriverWait
				.until(ExpectedConditions.presenceOfAllElementsLocatedBy(getByLocator(target)));
		return element;
	}

	public WebElement waitForWebFrame(String target) {
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);
		WebElement frame = webDriverWait.until(ExpectedConditions.presenceOfElementLocated(getByLocator(target)));
		return frame;
	}

	public boolean waitWebElementDisappear(String target, String value) {

		// WebDriverWait wait = new WebDriverWait(webDriver, 300);
		webDriverWait.until(ExpectedConditions.textToBePresentInElementLocated(getByLocator(target), value));

		boolean element = webDriverWait
				.until(ExpectedConditions.invisibilityOfElementWithText(getByLocator(target), value));
		return element;
	}

	public WebElement getWebElementNotHighLight(String target) {
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);
		WebElement element = webDriverWait.until(ExpectedConditions.visibilityOfElementLocated(getByLocator(target)));
		return element;
	}

	public WebElement getWebElementNotVisible(String target) {
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);
		WebElement element = webDriverWait.until(ExpectedConditions.presenceOfElementLocated(getByLocator(target)));
		return element;
	}

	public WebElement getClickAbleWebElement(String target) {
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);
		WebElement element = webDriverWait.until(ExpectedConditions.elementToBeClickable(getByLocator(target)));
		highlightElement(webDriver, element);
		return element;
	}

	public void acceptAlert() {
		webDriver.switchTo().alert().accept();
	}

	public void setScreenshotFilename(String filename) {
		imageFilename = filename;
	}

	public void setCaseId(String testCaseId) {
		caseId = testCaseId;
	}

	private void captureScreenshot(WebDriver driver) {

		if (driver == null)
			screenshotCurrentPage(webDriver, folderPath, getNewImageName(), null);
		else
			screenshotCurrentPage(driver, folderPath, getNewImageName(), null);
	}

	public void captureScreenshot(WebDriver driver, String strMessage) {

		if (driver == null)
			screenshotCurrentPage(webDriver, null, getNewImageName(), strMessage);
		else
			screenshotCurrentPage(driver, null, getNewImageName(), strMessage);
	}

	public void selectAndWait(String target, String value) {
		waitForAWebElementVisible(getWebElement(target));
		select(target, value);
	}

	public void chooseAValueFromSelectList(WebDriver webDriver, By selectLocator, String value) {

		// wait for the element to be appeared
		waitForAWebElementVisible(selectLocator);

		Select select = new Select(webDriver.findElement(selectLocator));
		select.selectByVisibleText(value);
	}

	public boolean chooseAValueFromSelectList(WebElement webElement, By selectLocator, String value) {

		// wait for the element to be appeared
		waitForAWebElementVisible(selectLocator);

		try {
			Select select = new Select(webElement.findElement(selectLocator));

			select.selectByVisibleText(value);
		} catch (Exception e) {
			captureScreenshot(null, "Can't select value " + value + " in " + selectLocator.toString());
			return false;
		}
		return true;
	}

	/**
	 * Check whether element visible or not before clicking on it
	 * 
	 * @param webDriver
	 *            Selenium WebDriver
	 * @param xPath
	 *            xPath to locate element
	 */
	public void clickAWebElementByLocator(WebDriver webDriver, By byLocator) {
		WebElement webElement = getAClickableWebElementByLocator(webDriver, byLocator);

		try {
			tryToClick(webDriver, webElement);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

	/**
	 * Check whether element visible or not before clicking on it
	 * 
	 * @param webDriver
	 *            Selenium WebDriver
	 * @param xPath
	 *            xPath to locate element
	 * @throws Exception
	 */
	public void clickAWebElementByLocator(WebElement rootElement, By byLocator) throws Exception {
		WebElement webElement = getAClickableWebElementByLocator(rootElement, byLocator);
		tryToClick(null, webElement);
	}

	/**
	 * Provided name, check whether element visible or not before clicking on it
	 * 
	 * @param webDriver
	 *            Selenium WebDriver
	 * @param name
	 *            the content to be find in the text of element
	 */
	public void clickAWebElementByNameContains(WebDriver webDriver, String name) {
		WebElement webElement = getAClickableWebElementByNameContains(webDriver, name, null);
		try {
			tryToClick(webDriver, webElement);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

	/**
	 * Provided tag and name, check whether element visible or not before
	 * clicking on it
	 * 
	 * @param webDriver
	 *            Selenium WebDriver
	 * @param name
	 *            the content to be find in the text of element
	 * @param tagName
	 *            name of tag
	 */
	public void clickAWebElementByNameContains(WebDriver webDriver, String name, String tagName) {
		WebElement webElement = getAClickableWebElementByNameContains(webDriver, name, tagName);
		try {
			tryToClick(webDriver, webElement);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

	/**
	 * Check whether element visible or not before clicking on it
	 * 
	 * @param webDriver
	 *            Selenium WebDriver
	 * @param xPath
	 *            xPath to locate element
	 */
	public void clickAWebElementByXpath(WebDriver webDriver, String xPath) {
		clickAWebElementByLocator(webDriver, By.xpath(xPath));
	}

	public void clickOnAnElementById(WebDriver webDriver, String id) {
		clickOnAnElementByLocator(webDriver, By.id(id));
	}

	public void clickOnAnElementByLocator(WebDriver webDriver, By by) {
		try {
			tryToClick(webDriver, getAClickableWebElementByLocator(webDriver, by));
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

	public void clickOnAnElementByName(WebDriver webDriver, String name) {
		String xpath = "//*[contains(text(),\"" + name + "\")]";
		clickOnAnElementByXpath(webDriver, xpath);
	}

	public void clickOnAnElementByXpath(WebDriver webDriver, String xpath) {
		clickOnAnElementByLocator(webDriver, By.xpath(xpath));
	}

	public WebElement getAClickableWebElementById(WebDriver webDriver, String Id) {

		return getAClickableWebElementByLocator(webDriver, By.id(Id));
	}

	/**
	 * Check whether element visible or not before return on it
	 * 
	 * @param webDriver
	 *            Selenium WebDriver
	 * @param xPath
	 *            xPath to locate element
	 * @return
	 */
	public WebElement getAClickableWebElementByLocator(WebDriver webDriver, By byLocator) {

		try {
			webDriverWait.until(ExpectedConditions.elementToBeClickable(byLocator));
		} catch (Exception e) {
			captureScreenshot(webDriver,
					"Time out after waiting for the element: " + byLocator.toString() + " to be clickable");
			e.printStackTrace();
		}

		return webDriver.findElement(byLocator);
	}

	/**
	 * Check whether element visible or not before return on it
	 * 
	 * @param currentBrowser
	 *            Selenium WebDriver
	 * @param xPath
	 *            xPath to locate element
	 * @return
	 * @throws Exception
	 */
	public WebElement getAClickableWebElementByLocator(WebElement webElement, By byLocator) throws Exception {

		try {
			webDriverWait.until(ExpectedConditions.elementToBeClickable(byLocator));
		} catch (Exception e) {
			captureScreenshot(null, "Tried to get the element: " + byLocator.toString());
			e.printStackTrace();
			throw new Exception("Time out waiting for element to be clickable: " + byLocator.toString());
		}

		return webElement.findElement(byLocator);
	}

	/**
	 * Providing tag name and name of element This function will wait for the
	 * element can be clickable before returning it
	 * 
	 * @param webDriver
	 * @param name
	 *            the content to be find in the text of element
	 * @param tagName
	 *            name of tag
	 * @return
	 */
	public WebElement getAClickableWebElementByNameContains(WebDriver webDriver, String name, String tagName) {

		String xPath;
		if (tagName == null)
			xPath = "//*[contains(text(),\"" + name + "\")]";
		else
			xPath = "//" + tagName + "[contains(text(),\"" + name + "\")]";

		return getAClickableWebElementByXpath(webDriver, xPath);
	}

	/**
	 * Check whether element visible or not before return on it
	 * 
	 * @param webDriver
	 *            Selenium WebDriver
	 * @param xPath
	 *            xPath to locate element
	 * @return
	 */
	public WebElement getAClickableWebElementByXpath(WebDriver webDriver, String xPath) {

		return getAClickableWebElementByLocator(webDriver, By.xpath(xPath));
	}

	/**
	 * Check whether element visible or not before return on it
	 * 
	 * @param currentBrowser
	 *            Selenium WebDriver
	 * @param xPath
	 *            xPath to locate element
	 * @return
	 * @throws Exception
	 */
	public WebElement getAClickableWebElementByXpath(WebElement webElement, String xPath) throws Exception {
		return getAClickableWebElementByLocator(webElement, By.xpath(xPath));
	}

	public void screenshotCurrentPage(WebDriver webDriver, String strMessage) {
		screenshotCurrentPage(webDriver, null, null, strMessage);
	}

	public void screenshotCurrentPage(WebDriver webDriver, String fileName, String strMessage) {
		screenshotCurrentPage(webDriver, null, fileName, strMessage);
	}

	private String getNewImageName() {

		DateFormat dateFormat = new SimpleDateFormat("_yyyy_MM_dd");
		Calendar cal = Calendar.getInstance();
		String current = dateFormat.format(cal.getTime());

		String result = imageFilename + current + imageExtension;

		// set current screenshot path
		currentScreenShot = result;

		return result;
	}

	private String getNewPageSourceName() {
		String result = pageSourceFilename + Integer.toString(PageSourceCount) + pageSourceExtension;
		PageSourceCount++;
		return result;
	}

	public void captureCurrentScreen(String value) {
		String path = "";
		if (value != null && !value.isEmpty()) {
			path = value;
		} else {
			DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
			Calendar cal = Calendar.getInstance();
			String current = dateFormat.format(cal.getTime());
			path = this.folderPath + current + "/ExpectedFolder/";
		}

		screenshotCurrentPage(webDriver, path, null, null);
	}

	public void screenshotCurrentPage(WebDriver webDriver, String folderPath, String fileName, String strMessage) {

		if ("true".equalsIgnoreCase(PropertiesUtils.getConfigValue("att.system.silenceMode"))) {
			log.info("We are testing in silence mode. Take screen shot functionality was turned off.");
			return;
		}

		File scrFile;

		if (folderPath == null) {
			DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
			Calendar cal = Calendar.getInstance();
			String current = dateFormat.format(cal.getTime());
			folderPath = this.folderPath + current + "/ErrorFolder/";
		}

		// create file name
		if (fileName == null) {
			fileName = getNewImageName();
		}

		scrFile = ((TakesScreenshot) webDriver).getScreenshotAs(OutputType.FILE);

		try {
			// if count == 1; delete all the folder
			// if(ImageCount == 1)
			// FileUtils.cleanDirectory(new File(folderPath));

			FileUtils.copyFile(scrFile, new File(folderPath + fileName));

			// capture path for report
			ScreenshotHandler.addScreenshot(caseId, new Screenshot(folderPath, fileName));

			if (strMessage == null)
				log.info("Image of current page has been saved: " + folderPath + fileName);
			else
				log.info(strMessage + "\nImage of current page has been saved: " + folderPath + fileName);

			// save page source if want
			// WebUtils.savePageSourceToFile(webDriver, null, null);

		} catch (IOException e) {
			e.printStackTrace();
		}
	}

	public void selectItemOnDropDownList(WebDriver webDriver, WebElement selectWebElement, int order) {

		waitForAWebElementVisibleThenClick(selectWebElement);

		Actions actions = new Actions(webDriver);
		actions.moveToElement(selectWebElement);
		for (int i = 0; i < order; i++) {
			actions.sendKeys(Keys.ARROW_DOWN);
		}
		actions.sendKeys(Keys.ENTER).build().perform();
	}

	/**
	 * Print out the present of this element
	 * 
	 * @param webElement
	 */
	public void traceElement(WebElement webElement) {

		try {
			System.out.println("tag name: " + webElement.getTagName());
		} catch (Exception ex) {
			System.out.println("The element doesn't appear!");
		}
	}

	/**
	 * This function capture the current screen for further diagnose
	 * 
	 * @param webDriver
	 *            can be null
	 * @param webElement
	 *            element try to click
	 * @throws Exception
	 */
	private void tryToClick(WebDriver webDriver, WebElement webElement) throws UnsupportedOperationException {

		int iTryTime = 5;// try 2 times

		int i = 0;
		while (i < iTryTime) {

			try {

				webElement.click();

				// only print out if trying more than 1 time
				if (i > 0)
					log.trace("Success to click on element: \"" + webElement + "\" in " + i + " times");

				// if success, break out the loop
				break;

			} catch (Exception e) {

				captureScreenshot(webDriver, "Tried to click on element: \"" + webElement + "\".");

				// wait for the element to clickable again
				waitForAWebElementClickable(webElement);

				if (i == iTryTime - 1)
					throw new UnsupportedOperationException();
				// e.printStackTrace();
			}
			++i;
		}
	}

	/**
	 * tryToClick private method
	 * 
	 * @throws Exception
	 */
	public void tryToClick(By byLocator) throws UnsupportedOperationException {
		WebElement currentElement = webDriver.findElement(byLocator);
		tryToClick(webDriver, currentElement);
	}

	public void waitForASelectVisibleThenChooseAnOption(WebElement selectWebElement, int order) {
		waitForAWebElementVisible(selectWebElement);

		Select productSelect = new Select(selectWebElement);
		List<WebElement> option = productSelect.getOptions();
		option.get(order).click();
	}

	/**
	 * Wait for the element to be appear
	 * 
	 * @param byLocator
	 *            By object to locate the web element
	 * @return true if the element is visible in the allowed time
	 */
	public boolean waitForAWebElementVisible(By byLocator) {
		try {
			// WebDriverWait wait = new WebDriverWait(webDriver,300);
			webDriverWait.until(ExpectedConditions.elementToBeClickable(byLocator));
			// waitModel().until().element(byLocator).is().visible();
			// waitModel().until().element(byLocator).is().enabled();
			// waitModel().until().element(byLocator).is().present();
		} catch (Exception e) {
			// captureScreenshot(null);
			// e.printStackTrace();
			return false;
		}

		return true;
	}

	public boolean waitForAWebElementVisibleWithText(By byLocator, String value) {
		try {
			// WebDriverWait wait = new WebDriverWait(webDriver,300);
			webDriverWait.until(ExpectedConditions.textToBePresentInElementLocated(byLocator, value));
			// waitModel().until().element(byLocator).is().visible();
			// waitModel().until().element(byLocator).is().enabled();
			// waitModel().until().element(byLocator).is().present();
		} catch (Exception e) {
			captureScreenshot(null);
			// e.printStackTrace();
			return false;
		}

		return true;
	}

	public boolean checkForAWebElementVisible(By byLocator, long value) {
		try {
			WebDriverWait wait = new WebDriverWait(webDriver, value);
			// WebDriverWait wait = new WebDriverWait(webDriver, 300);
			wait.until(ExpectedConditions.visibilityOfElementLocated(byLocator));
			// waitModel().until().element(byLocator).is().visible();
			// waitModel().until().element(byLocator).is().enabled();
			// waitModel().until().element(byLocator).is().present();
		} catch (Exception e) {
			// captureScreenshot(null);
			// e.printStackTrace();
			return false;
		}

		return true;
	}

	public boolean checkForAWebElementInVisible(By byLocator, long value) {
		try {
			WebDriverWait wait = new WebDriverWait(webDriver, value);
			// WebDriverWait wait = new WebDriverWait(webDriver, 300);
			wait.until(ExpectedConditions.invisibilityOfElementLocated(byLocator));
			// waitModel().until().element(byLocator).is().visible();
			// waitModel().until().element(byLocator).is().enabled();
			// waitModel().until().element(byLocator).is().present();
		} catch (Exception e) {
			// captureScreenshot(null);
			// e.printStackTrace();
			return false;
		}

		return true;
	}

	public boolean checkForAWebElementExist(By byLocator) {
		try {
			WebDriverWait wait = new WebDriverWait(webDriver, 10);
			// WebDriverWait wait = new WebDriverWait(webDriver, 300);
			wait.until(ExpectedConditions.elementToBeClickable(byLocator));
			// waitModel().until().element(byLocator).is().visible();
			// waitModel().until().element(byLocator).is().enabled();
			// waitModel().until().element(byLocator).is().present();
		} catch (Exception e) {
			// captureScreenshot(null);
			// e.printStackTrace();
			return false;
		}

		return true;
	}

	public boolean checkAnElementDisplayInAnotherFrame(String target) {
		boolean elements = false;
		String[] targets = target.split("::::");
		waitForWebFrame(targets[0]);
		webDriver.switchTo().frame(0);
		try {
			WebElement element = getWebElement(targets[1]);
			elements = element.isDisplayed();
			// if (elements)
			waitMe(3000);
			webDriver.switchTo().defaultContent();
		} catch (WebDriverException e) {
			webDriver.switchTo().defaultContent();
			return elements;
		}
		return elements;
	}

	public boolean waitForAWebElementClickable(By byLocator) {

		log.info(byLocator.toString() + " wait to be clickable");
		try {
			// waitModel().until(ExpectedConditions.visibilityOfElementLocated(byLocator));
			// waitModel().until(ExpectedConditions.elementToBeClickable(byLocator));

			// added by yle5
			webDriverWait.until(ExpectedConditions.elementToBeClickable(byLocator));
		} catch (Exception e) {
			captureScreenshot(null, "Timeout after waiting for an element to be clickable: " + byLocator.toString());
			e.printStackTrace();
			return false;
		}

		return true;
	}

	public boolean waitForAWebElementToBeCheckable(By byLocator) {
		log.info(byLocator.toString() + " wait to be checkable");
		try {
			// added by yle5
			webDriverWait.until(ExpectedConditions.visibilityOfElementLocated(byLocator));
		} catch (Exception e) {
			captureScreenshot(null, "Timeout after waiting for an element to be checkable: " + byLocator.toString());
			e.printStackTrace();
			return false;
		}

		return true;
	}

	/**
	 * Wait for the element to be clickable
	 * 
	 * @param byLocator
	 *            By object to locate the web element
	 * @return true if the element is visible in the allowed time
	 */
	public boolean waitForAWebElementClickable(WebElement webElement) {
		try {
			webDriverWait.until(ExpectedConditions.visibilityOf(webElement));

			// //mimic ExpectedConditions.elementToBeClickable(): Assumpt that
			// if element is enable and visible: it can be click
			// waitModel().until().element(webElement).is().visible();
			// waitModel().until().element(webElement).is().enabled();
		} catch (Exception e) {
			captureScreenshot(null, "Timeout after waiting for an element to be clickable: " + webElement.toString());
			// e.printStackTrace();
			return false;
		}

		return true;
	}

	public void savePageSourceToFile(WebDriver webDriver, String filePath, String fileName) {
		String pageSource = webDriver.getPageSource();

		PrintWriter out;
		try {

			// create folder path
			if (filePath == null)
				filePath = folderPath;

			// create file name
			if (fileName == null) {
				fileName = getNewPageSourceName();
			}

			out = new PrintWriter(filePath + fileName);
			out.println(pageSource);
			out.close();

			log.trace("Page source has been save to file: \"" + filePath + fileName + "\"");

		} catch (FileNotFoundException e) {
			e.printStackTrace();
		}
	}

	public boolean waitForAWebElementClickable(String xpath) {
		return waitForAWebElementClickable(By.xpath(xpath));
	}

	public boolean waitForAWebElementVisible(String xpath) {
		return waitForAWebElementVisible(By.xpath(xpath));
	}

	public void waitForAWebElementVisible(WebDriver webDriver, By byLocator) {
		try {
			webDriverWait.until(ExpectedConditions.elementToBeClickable(byLocator));
		} catch (Exception e) {
			captureScreenshot(webDriver, "Timeout after waiting for an element to be visible: " + byLocator.toString());
			// e.printStackTrace();
		}
	}

	public void waitForAWebElementVisible(WebElement webElement) {

		try {
			webDriverWait.until(ExpectedConditions.visibilityOf(webElement));
		} catch (Exception e) {
			captureScreenshot(null);
			e.printStackTrace();
		}

	}

	public void waitForAWebElementVisibleThenClick(WebElement webElement) {
		waitForAWebElementVisible(webElement);

		try {
			tryToClick(null, webElement);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

	public void waitGuiUntilElementAttributeContains(WebElement webElement, String xPath, String attribute,
			String value) {
		try {
			webDriverWait.until(ExpectedConditions.visibilityOf(webElement));
		} catch (Exception e) {
			captureScreenshot(null);
			e.printStackTrace();
		}
	}

	/**
	 * @return the webDriver
	 */
	public WebDriver getWebDriver() {
		return webDriver;
	}

	/**
	 * @param webDriver
	 * @param elementId
	 * @param value
	 */
	public static void typeToElementHasId(WebDriver webDriver, String elementId, String value) {
		WebElement element = webDriver.findElement(By.id(elementId));

		if (webDriver instanceof JavascriptExecutor) {

			JavascriptExecutor js = (JavascriptExecutor) webDriver;
			String excutorString = "return document.getElementById('" + elementId + "').value =\"" + value + "\";";

			// focus to element
			element.click();
			js.executeScript(excutorString);

			// notify AngularJS that there was change
			element.sendKeys(Keys.BACK_SPACE);

			// send the last characters
			element.sendKeys(value.substring(value.length() - 1));
		} else {
			log.debug("JavascriptExecutor in this browser. Try to use Selenium sendKeys method "
					+ "to type value to element has id: \"" + elementId + "\".");
			element.sendKeys(value);
		}

	}

	/**
	 * this function handle only "clickOnAnOption" case. Need change if there
	 * was changed in the core
	 * 
	 * @param target
	 * @return
	 */
	public String getStringLocatorFromTargetString(String target) {
		String[] options = target.split("::::");

		// get the first locator
		int iIndexOfLocator = options[0].indexOf("=") + 1;
		return options[0].substring(iIndexOfLocator);
	}

	/**
	 * return the Xpath for the element with "value" text
	 * 
	 * @param value
	 *            content of element want to get
	 * @return
	 */
	public String getXpathForClickOnText(String value) {
		return "//*[text()=\"" + value + "\"]";
	}

	/**
	 * get Xpath for the element store Rider's premium value
	 * (//*[text()="Accelerated Disability" ]/../../div[@class="card-data
	 * ng-binding"])[3]/span[1]
	 * 
	 * @param currentFocusingElementXpath
	 *            xpath of focusing element (based on their text)
	 * @return
	 */
	public String getXpathForRiderValue(String currentFocusingElementXpath) {
		return "(" + currentFocusingElementXpath + "/../../div[@class=\"card-data ng-binding\"])[3]/span[1]";
	}

	public static String getCurrentTime() {
		SimpleDateFormat localSimpleDateFormat = new SimpleDateFormat("dd-MMM-yyyy hh:mm:ss");
		Date localDate = new Date();
		return localSimpleDateFormat.format(localDate);
	}

	public static void main(String[] args) {
		DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
		Calendar cal = Calendar.getInstance();
		cal.add(Calendar.YEAR, -10);
		String current = dateFormat.format(cal.getTime());
		System.out.println(current);
	}

	private void highlightElement(WebDriver driver, WebElement element) {
		if ("true".equalsIgnoreCase(isHighlighWebElement)) {
			JavascriptExecutor js = (JavascriptExecutor) driver;
			String style = element.getAttribute("style");
			js.executeScript("arguments[0].setAttribute('style', arguments[1]);", element,
					"border: 5px solid red;" + style);
			waitMe(300);
			if (style.endsWith(";"))
				style = style.substring(0, style.length() - 1);
			js.executeScript("arguments[0].setAttribute('style', arguments[1]);", element, style);
		}
	}

	public String getImageExtension() {
		return imageExtension;
	}

	public String getCurrentScreenShoot() {
		return currentScreenShot;
	}

	/**
	 * Select BI on "BI Selection" dialog.
	 * 
	 * @param target
	 * @param value
	 *            : list name of product, example: eEASY essential<>eSAVE flexi
	 */
	public void selectBI(String target, String value) {
		String checkBoxPath = "xpath:://*[text()='PRODUCT_NAME']/../..//input[@ng-model=\"illustration.checked\"]";
		String[] productNames = value.split("<>");
		for (String product : productNames) {
			click(checkBoxPath.replaceAll("PRODUCT_NAME", product));
		}
	}

	public ExpectedCondition<Boolean> elementHasStoppedMoving(final WebElement element) {
		return new ExpectedCondition<Boolean>() {
			@Override
			public Boolean apply(WebDriver driver) {
				Point initialLocation = ((Locatable) element).getCoordinates().inViewPort();
				waitMe(200);
				Point finalLocation = ((Locatable) element).getCoordinates().inViewPort();
				return initialLocation.equals(finalLocation);
			}
		};
	}

	public void waitUntilElementInvisible(String target) {
		// waitMe(1000);
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);// sleep a
		// short
		// time for a
		// given element
		// to be
		// visible, then
		// wait until it
		// become
		// invisible.
		webDriverWait.until(ExpectedConditions.invisibilityOfElementLocated(getByLocator(target)));
	}

	public void waitUntilElementWithValueInvisible(String target, String value) {
		// WebDriverWait wait = new WebDriverWait(webDriver, 300);// sleep a
		// short
		// time for a
		// given element
		// to be
		// visible, then
		// wait until it
		// become
		// invisible.
		webDriverWait.until(ExpectedConditions.invisibilityOfElementWithText(getByLocator(target), value));
	}

	public String getURL() {

		return webDriver.getCurrentUrl();
	}

	/**
	 * 
	 * @param target
	 * @param value
	 *            (value attributeName::compareValue)
	 */
	public void checkValueAttribute(String target, String value) {
		WebElement element = getWebElement(target);
		/** capture screenshot before check **/
		/*
		 * if(!Directory.takeScreenshot){ captureScreenshot(null,
		 * "Capture screenshot for checking" + value); }
		 */
		// template attributeName::compare value
		String[] arr = value.split("##");
		if (arr.length == 2) {
			assertEquals(element.getAttribute(arr[0]), arr[1]);
			log.debug("Target: " + target + " , get from --" + arr[0] + "-- attribute, value to compare --" + arr[1]
					+ "--");
		} else
			log.debug("Target: " + target
					+ ", The value in excel file is not match with template atributeName##compareValue");
	}

	/**
	 * 
	 * @param target
	 * @param value
	 *            (value attributeName##compareValue)
	 */
	public boolean checkCompareValueAttribute(String target, String value) {
		WebElement element = getWebElement(target);
		/** capture screenshot before check **/
		/*
		 * if(!Directory.takeScreenshot){ captureScreenshot(null,
		 * "Capture screenshot for checking" + value); }
		 */
		// template attributeName::compare value
		String[] arr = value.split("##");
		if (arr.length == 2) {
			assertEquals(element.getAttribute(arr[0]), arr[1]);
			log.debug("Target: " + target + " , get from --" + arr[0] + "-- attribute, value to compare --" + arr[1]
					+ "--");
			return true;
		} else if (arr.length == 1) {// case put to context = blank
			assertEquals(element.getAttribute(arr[0]), "");
			log.debug("Target: " + target + " , get from --" + arr[0] + "-- attribute, value to compare --' '--");
			return true;
		} else
			log.debug("Target: " + target
					+ ", The value in excel file is not match with template atributeName##compareValue");
		return false;
	}

	public void setMainWindowHandlerId() {
		mainWindowHandlerId = webDriver.getWindowHandle();
	}

	public String getPDFFilePath(int timeout) {
		String popUpURL = "";
		int count = 0;
		do {
			Set<String> setWindowHandlerId = webDriver.getWindowHandles();
			for (String handlerId : setWindowHandlerId) {
				if (!handlerId.equalsIgnoreCase(mainWindowHandlerId)) {
					popUpURL = webDriver.switchTo().window(handlerId).getCurrentUrl();
					break;
				}
			}

			if (popUpURL.isEmpty()) {
				/** Wait web driver receive the response from proxy **/
				waitMe(100);
			}

			if (count++ > 30) {
				break;
			}
		} while (popUpURL.isEmpty());

		waitMe(2000);

		// ((JavascriptExecutor) webDriver).executeScript("window.focus();");
		// Trick capture screenshot to active popup window
		// File scrFile =
		// ((TakesScreenshot)webDriver).getScreenshotAs(OutputType.FILE);
		captureCurrentScreen(null);

		waitMe(1000);

		/**
		 * Save pdf file
		 */
		String saveDir = System.getProperty("user.dir") + "\\Downloads";
		try {
			File saveDirFile = new File(saveDir);
			if (saveDirFile.exists()) {
				FileUtils.deleteDirectory(saveDirFile);
			}
		} catch (IOException e) {
			e.printStackTrace();
		}

		Directory.mkDirs(saveDir);
		String fileName = saveDir + "\\" + caseId;
		RobotUtil.saveAsDialogHandler(fileName);

		/** Waiting for file to download to computer **/
		waitMe(5000);

		/** Switch to main handler */
		webDriver.switchTo().window(mainWindowHandlerId);

		return fileName;
	}

	public InputStream getInputStream(String path) {
		DownloadUtil downloader = new DownloadUtil(webDriver);
		return downloader.dowload(path);
	}

	public void setOverlayTimeout(long timeoutOverlay) {
		// overlayTimeout in SECONDS, get from testng.xml
		overlayTimeout = timeoutOverlay;
		overlayWait = new WebDriverWait(webDriver, timeoutOverlay);
	}

	public void checkInvisible(String target, String value) {
		if ("Yes".equalsIgnoreCase(value)) {
			assertTrue(webDriverWait.until(ExpectedConditions.invisibilityOfElementLocated(getByLocator(target))));
		}
	}

	// public void checkVisible(String target, String value) {
	// boolean check = true;
	// if ("Yes".equalsIgnoreCase(value)) {
	// assertTrue(webDriverWait.until(ExpectedConditions
	// .visibilityOfElementLocated(getByLocator(target))));
	// }
	// }
	public int getResponseCode(String urlString) throws MalformedURLException, IOException {
		URL url = new URL(urlString);
		HttpURLConnection huc = (HttpURLConnection) url.openConnection();
		huc.setRequestMethod("GET");
		huc.connect();
		return huc.getResponseCode();
	}

	// public void Check_Age(String target, String value){
	//
	// Assert
	// }

	public void checkHttpResponseCode(String target, String value) throws IOException {
		WebElement links = getWebElement(target);
		if (!(links.getAttribute(value) == null) && !(links.getAttribute(value).equals(""))) {
			String link = links.getAttribute(value).substring(5, links.getAttribute(value).length()).replace("%3A",
					":");
			if (link.contains("http")) {
				statusCode = getResponseCode(link.trim());
				if (statusCode != 200) {
					fail(link + " gave a response code of " + statusCode);
				}
			}
		}
	}

	/*
	 * public void checkBrokenLink(String target, String value) { Response
	 * response; // Get all the links on the page WebElement links =
	 * getWebElement(target); String link; link = links.getAttribute(value);
	 * response = given().get(link).then().extract().response(); if (200 !=
	 * response.getStatusCode()) { System.out.println(link +
	 * " gave a response code of " + response.getStatusCode()); } }
	 */
}


#