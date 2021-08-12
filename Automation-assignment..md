package listconcept;

import java.util.HashMap;
import java.util.Map;
import java.util.Map.Entry;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;

public class Assignment {

	public static void main(String[] args) {
		// TODO Auto-generated method stub


		driver.get("https://www.hackerrank.com/leaderboard");
		
		
		String RowXpath = "//body/div[@id='content']/div[@class='ui-kit-root']/div[@class='body-wrap community-page leaderboard-page']/div[@class='show-cookie-banner']/div[@class='theme-m new-design']/div[@class='community-content']/div[@class='global-leaderboard-v2 leaderboard-ratings']/div[@class='container']/div[@class='panes-container']/section[@class='leaderboard-section left-pane']/div[@class='ui-tabs-wrap']/div[@id='tab-1-content-0']/section[@class='theme-m ui-leaderboard']/div[@class='general-table-wrapper']/div[@class='general-table']/div[@class='ui-table ui-leaderboard-table first-col-raised']/div[@class='table-body']/div[3]";
		
		
		String Hacker = "//a[normalize-space()='I_love_Tanya']";
		
		String rank = "//span[normalize-space()='03']";
		
		String Country = "//img[@alt='flag of Ukraine']";
		
		String Score = "//span[normalize-space()='2862.03']";
		
		String HackerColumnHeader = "//div[contains(text(),'Hacker')]";
		
          String rankColumnHeader = "//div[contains(text(),'Rank')]";
		
		String CountryColumnHeader = "//span[@class='selected-column']";
		
		String ScoreColumnHeader = "//div[contains(text(),'Score')]"; 
		
		
		
	WebElement row =	driver.findElement(By.xpath("RowXpath"));
	
	String Hackerkey = driver.findElement(By.xpath("HackerColumnHeader")).getText();
	
	String RankKey = driver.findElement(By.xpath("rankColumnHeader")).getText();
	
	String CountryKey = driver.findElement(By.xpath("CountryColumnHeader")).getText();

	
	String ScoreKey = driver.findElement(By.xpath("ScoreColumnHeader")).getText();
	
	
	
	
    String HackerValue = driver.findElement(By.xpath("Hacker")).getText();
	
	String RankValue = driver.findElement(By.xpath("rank")).getText();
	
	String CountryValue = driver.findElement(By.xpath("Country")).getText();

	
	String ScoreValue = driver.findElement(By.xpath("Score")).getText();
	
	Map<String,String> hm = new HashMap<String,String>();
	
	hm.put(Hackerkey, HackerValue);
	hm.put(RankKey, RankValue);
	hm.put(CountryKey,CountryValue );
	hm.put(ScoreKey,ScoreValue );
	
	
	for(Entry m :hm.entrySet()) {
		
		System.out.println(m.getKey() + " "+ m.getValue());
	}
	

	
	

		
		
		
		
		
	}

}
