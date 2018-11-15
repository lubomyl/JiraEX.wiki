**Configure the client app as a consumer in Jira, using application links:**

1. In Jira, navigate to **cog icon > Applications > Application links.**
2. In the field, ‘Enter the URL of the application you want to link’, enter any URL, e.g. http://example.com/ and click **Create new link**. You’ll get a warning that ‘No response was received from the URL you entered’. Ignore it and click **Continue**.
3. On the first screen of the **Link applications** dialog, enter anything you want in the fields. However, make sure you tick the **Create incoming link** checkbox.

![](https://developer.atlassian.com/cloud/jira/platform/images/jdev-oauth-applink1.png)

4. The next screen of the Link applications dialog is where you enter the consumer details for the sample client. Set it to the following values:
* **Consumer key** = OauthKey
* **Consumer name** = JiraEX
* **Public key** = **IGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDlji7b2ToTHoAhI7dOGWzCbJ2+/VSpsSuym3WElSWBorUEOmQi6BEM+9AQJdVlv1RSDO3R+WCfoIW3hBPHqOh69Nsis7OOIdABbtchbxsVOyb16ISflAK5rPS/zhkBU3F9ehdoe+U+/r/FyHx1cSdy3DCYLwG5i79czKQYZIkWMQIDAQAB**
5. Click **Continue**. You should end up with an application link that looks like like this:


***

> Original [OAuth for REST APIs](https://developer.atlassian.com/cloud/jira/platform/jira-rest-api-oauth-authentication/), atlassian.com