# INFORMATICA Java ETL Transformation for REST response JSON Parsing
## Import
* import java.io.BufferedReader;
* import java.io.IOException;
* import java.io.InputStreamReader;
* import java.net.HttpURLConnection;
* import java.net.MalformedURLException;
* import java.net.URL;

* import org.json.JSONArray;
* import org.json.JSONException;
* import org.json.JSONObject;
* import org.json.simple.parser.JSONParser;

## Add output ports 
* Name
* Salary
* Age
## On Input
	String output = null;
	String data= null;
try {

		URL url = new URL("http://dummy.restapiexample.com/api/v1/employees");
		HttpURLConnection conn = (HttpURLConnection) url.openConnection();
		conn.setRequestMethod("GET");
		conn.setRequestProperty("Accept", "application/json");

		BufferedReader br = new BufferedReader(new InputStreamReader(
			(conn.getInputStream())));
		logInfo("The number of null rows for this partition is : " );
		while ((output = br.readLine()) != null) {
			data=output;						
		}
		conn.disconnect();
	  } catch (MalformedURLException e) {
	  } catch (IOException e) {
	  }

try {

      final JSONParser parser = new JSONParser();
      final  JSONObject obj = new JSONObject(data);
      final JSONArray Empdata = obj.getJSONArray("data");
      final int n = Empdata.length();
      for (int i = 0; i < n; ++i) {
          final JSONObject person = Empdata.getJSONObject(i);
          logInfo("employee_name" + person.getString("employee_name"));
          Name = person.getString("employee_name");
          Salary =  person.getString("employee_salary");
          Age = person.getString("employee_age");
         generateRow();
      }
}
 catch (Exception e) {

 	   logInfo("Error  : " + e);
 }

### NOTE
Java Transformation -> Advanced -> Classpath :
Update imported java library classpath 

 