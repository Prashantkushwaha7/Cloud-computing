# Experiment 4 — Use GAE Launcher

## AIM
Use GAE launcher to launch the web applications.

## OBJECTIVE
Use the Google Cloud SDK and App Engine configuration files (like `app.yaml`) to deploy a static HTML website to Google App Engine.

## REQUIREMENTS
- **Cloud Platform:** Google Cloud Console
- **Tool:** Google Cloud SDK (gcloud)
- **Files:** `app.yaml`, `index.html`

## THEORY
In the Python environment for Google App Engine, the `app.yaml` file acts as the deployment descriptor. It maps URL handlers to static files or scripts, allowing easy deployment of web applications and static sites.

## ALGORITHM
1. Start.
2. Create a new Google Cloud Console project and retrieve the Project ID.
3. Install and initialize the Google Cloud SDK.
4. Set up the project directory structure.
5. Create an `app.yaml` file to configure handlers for static files.
6. Create an `index.html` file to serve the content.
7. Use the `gcloud app deploy` command to upload and deploy the application.
8. Use `gcloud app browse` to view the running application in the browser.
9. Stop.

## PROCEDURE

1. Create a new Cloud Console project or retrieve the project ID of an existing project to use.
2. Go to the project page.
3. Install and then initialize the Google Cloud SDK.
4. Set up the basic structure for the project. Create a directory with the same name as your project ID.
5. The guide uses the following structure:
   - `app.yaml`: Configure the settings.
   - `www/`: Directory to store static files (HTML, CSS, JS).
   - `www/index.html`: An HTML file displaying content.
6. Create the `app.yaml` file in your application's root directory.
7. Create an `index.html` file in the `www` directory.
8. **Deploying your application to App Engine:**
   - Run the following command from within the root directory (where `app.yaml` is located):
     ```bash
     gcloud app deploy
     ```
   - *Optional:* Include the `--project` flag to specify an alternate Cloud Console project ID.
9. **Viewing your application:**
   - Run the following command to launch your browser:
     ```bash
     gcloud app browse
     ```

## RESULT
Thus a GAE launcher is used to launch the web applications and successfully executed.
