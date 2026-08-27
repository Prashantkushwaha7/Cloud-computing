# Experiment 3 — Install Google App Engine and Create Web App

## AIM
Install Google App Engine. Create a hello world app and other simple web applications using python/java.

## OBJECTIVE
Set up the Google App Engine (GAE) environment using the Java SDK and Eclipse IDE, and deploy a basic "Hello World" web application locally and to the cloud.

## REQUIREMENTS
- **IDE:** Eclipse
- **Plugin:** Google Plugin for Eclipse
- **SDK:** Google App Engine Java SDK
- **Language:** Java

## THEORY
Google App Engine is a Platform as a Service (PaaS) offering that allows developers to build and host web applications on Google's infrastructure. It abstracts the underlying server management and scales automatically depending on the web traffic.

## ALGORITHM
1. Start.
2. Install the Google Plugin for Eclipse and the Google App Engine Java SDK.
3. Create a New Web Application Project in Eclipse.
4. Uncheck "Use Google Web Toolkit" and configure the GAE SDK.
5. Provide a project name (e.g., `HelloWorld`) and package.
6. Verify the generated standard Java web project structure.
7. Configure the application ID in the `appengine-web.xml` file.
8. Run the application locally using the DevAppServer and verify it in the browser at `http://localhost:8888/`.
9. Deploy the application to the Google App Engine cloud via the Eclipse plugin.
10. Verify the live application at `http://<your-app-id>.appspot.com/`.
11. Stop.

## PROCEDURE

1. **Install Google Plugin for Eclipse:**
   - Follow the guide to install the Google Plugin for Eclipse. If installing the GAE Java SDK together with the plugin, proceed to step 2. Otherwise, extract the GAE Java SDK.
2. **Create New Web Application Project:**
   - In the Eclipse toolbar, click on the Google icon, and select "New Web Application Project...".
   - Deselect "Google Web ToolKit", and link your GAE Java SDK via the "configure SDK" link.
   - Click finish, and the Google Plugin for Eclipse will generate a sample project automatically.
3. **Review Directory Structure:**
   - Check the standard Java web project structure (src, META-INF, war, WEB-INF, lib, classes).
   - The `appengine-web.xml` file is required by GAE to run and deploy the application.
4. **Run it locally:**
   - Right-click on the project and run as "Web Application".
   - Access URL `http://localhost:8888/` and verify the output.
5. **Deploy to Google App Engine:**
   - Register an account on `https://appengine.google.com/`, and create an application ID for your web application (e.g., `mkyong123`).
   - Put the application ID in `appengine-web.xml`.
   - Click on the GAE deploy button on the toolbar, sign in with your Google account, and click the Deploy button.
   - Access the deployed app at `http://mkyong123.appspot.com/`.

## RESULT
Thus the Google App Engine is installed successfully and a web application to display hello world using java/python is developed and deployed in the GAE.
