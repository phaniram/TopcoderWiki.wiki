HP Haven Twitter Analysis Tutorial Challenge
================

This is a guide to teach you how to use IdolOnDemand SentimentAnalysis API on Tweets. 

## Prerequisites
1. Vertica VM  
   For Vertica Setup in local VMWare instance follow 
   http://www.topcoder.com/challenge-details/30048444/?type=develop&noncache=true
2. IDOL OnDemand API Key	
   Register at : http://www.idolondemand.com/signup.html
   Obtain API Key at : https://www.idolondemand.com/developer/apis
3. Twitter Keys and Access Tokens  
   * Sign-In to twitter and navigate to https://apps.twitter.com/app/new to create a new app
   * Fill in the details and create twitter application
   * Navigate to app created above. Generate Access Token and Token Secret.
   * You'll now have following Keys/Tokens	
      Consumer Key (API Key)	
      Consumer Secret (API Secret)	
      Access Token	
      Access Token Secret	

## Sample App

* Create a new "Dynamic Web Project" in Eclipse   
  Create "VerticaDBUtil.java"   
  Edit DB_CONNECTION according to your <VM_IP> and <VM_VERTICA_DB_NAME>


`import java.sql.Connection;`
`import java.sql.DriverManager;`
`import java.sql.ResultSet;`
`import java.sql.SQLException;`
`import java.sql.Statement;`

`public class VerticaDBUtil {`

	`private static Connection conn;`
	`private static final String DB_DRIVER = "com.vertica.jdbc.Driver";`
	`private static final String DB_CONNECTION = "jdbc:vertica://10.0.0.6:5433/TWIT_DB";`
	`private static final String DB_USER = "dbadmin";`
	`private static final String DB_PASSWORD = "password";`

	`static {`
		`try {`
			`Class.forName(DB_DRIVER);`
		`} catch (ClassNotFoundException ex) {`
			`ex.printStackTrace();`
		`}`
	`}`

	`public static Connection getDBConnection() throws SQLException {`
		`return conn = DriverManager.getConnection(DB_CONNECTION, DB_USER,`
				`DB_PASSWORD);`
	`}`

	`public static void beginTransaction() {`
		`if (conn != null) {`
			`try {`
				`conn.setAutoCommit(false);`
			`} catch (SQLException ex) {`
				`ex.printStackTrace();`
			`}`
		`}`
	`}`

	`public static void commit() {`
		`if (conn != null) {`
			`try {`
				`conn.commit();`
			`} catch (SQLException ex) {`
				`ex.printStackTrace();`
			`}`
		`}`
	`}`

	`public static void rollback() {`
		`if (conn != null) {`
			`try {`
				`conn.rollback();`
			`} catch (SQLException ex) {`
				`ex.printStackTrace();`
			`}`
		`}`
	`}`

	`public static void closeDBUtil(ResultSet rs, Statement stmt, Connection conn) {`
		`try {`
			`if (rs != null) {`
				`rs.close();`
				`rs = null;`
			`}`
		`} catch (SQLException ex) {`
			`ex.printStackTrace();`
		`}`

		`try {`
			`if (stmt != null) {`
				`stmt.close();`
				`stmt = null;`
			`}`
		`} catch (SQLException ex) {`
			`ex.printStackTrace();`
		`}`

		`try {`
			`if (conn != null) {`
				`conn.close();`
				`conn = null;`
			`}`
		`} catch (SQLException ex) {`
			`ex.printStackTrace();`
		`}`
	`}`
`}`
