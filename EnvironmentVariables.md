# Environment Variables for Cloud deployments

In Java cloud deployments (specifically using **Google Cloud Run** for this project), environment variables and configurations are defined and managed in several key locations depending on the level of security and whether they are environment-specific.

### 1. Cloud Run Service Configuration (Recommended)
For values that change between environments (development, staging, production), you define them directly on the **Cloud Run service**.

*   **Via Google Cloud Console:**
    *   Navigate to **Cloud Run** > Your Service > **Edit & Deploy New Revision**.
    *   Under the **Variables & Secrets** tab, you can add key-value pairs in the **Environment variables** section.
*   **Via Command Line (`gcloud`):**
    If you deploy using `gcloud`, you can set them using the `--set-env-vars` flag:
    ```bash
    gcloud run deploy [SERVICE_NAME] --set-env-vars DB_URL=jdbc:mysql://...,API_KEY=12345
    ```

### 2. Google Secret Manager (For Passwords & Keys)
For sensitive information like database passwords or API secrets, you should **never** define them as plain text environment variables. 
*   Store the secret in **Secret Manager**.
*   In the Cloud Run **Variables & Secrets** tab, click **Reference a Secret**.
*   This maps the secret to an environment variable in your Java container at runtime.
*   **CLI equivalent:**
    ```bash
    gcloud run deploy [SERVICE_NAME] --set-secrets DB_PASSWORD=db-password:latest
    ```

### 3. Maven Build Configuration ([pom.xml](cci:7://file:///Users/edwardblurock/git/WorkFlowProject/pom.xml:0:0-0:0) / Jib)
In your project's [backend-data-manager/pom.xml](cci:7://file:///Users/edwardblurock/git/WorkFlowProject/backend-data-manager/pom.xml:0:0-0:0), you are using the `jib-maven-plugin` to build your container. You can define default environment variables that are baked into the image here:

```xml
<plugin>
  <groupId>com.google.cloud.tools</groupId>
  <artifactId>jib-maven-plugin</artifactId>
  <configuration>
    <container>
      <environment>
        <SERVER_PORT>8085</SERVER_PORT>
        <JAVA_TOOL_OPTIONS>-Xms512m -Xmx1024m</JAVA_TOOL_OPTIONS>
      </environment>
    </container>
  </configuration>
</plugin>
```
*Note: This is useful for non-sensitive defaults, but they will be overwritten by any variables set in the Cloud Run service configuration.*

### 4. Application Properties ([application.properties](cci:7://file:///Users/edwardblurock/git/WorkFlowProject/backend-data-manager/src/main/resources/application.properties:0:0-0:0) / `.yml`)
For standard Java configurations that don't change frequently:
*   Located in [src/main/resources/application.properties](cci:7://file:///Users/edwardblurock/git/WorkFlowProject/backend-data-manager/src/main/resources/application.properties:0:0-0:0).
*   Spring Boot automatically allows you to override these properties using environment variables. For example, an environment variable named `SPRING_DATASOURCE_URL` will automatically override the `spring.datasource.url` property in your Java code.

### 5. IAM & Service Accounts (Automatic Config)
In your [FirebaseConfig.java](cci:7://file:///Users/edwardblurock/git/WorkFlowProject/backend-data-manager/src/main/java/info/blurock/datamanager/config/FirebaseConfig.java:0:0-0:0), you are using `GoogleCredentials.getApplicationDefault()`. In the cloud, this automatically pulls configuration (like project IDs and permissions) from the **Service Account** attached to the Cloud Run service. This avoids the need to define "credentials" as environment variables manually; the cloud environment handles the "handshake" automatically.

### Summary Table
| Type of Data | Recommended Location | Access in Java |
| :--- | :--- | :--- |
| **Passwords / Keys** | Secret Manager (mounted as Env Var) | `@Value("${VAR_NAME}")` or `System.getenv("VAR_NAME")` |
| **Env-Specific Config** | Cloud Run Console / `gcloud` flags | `System.getenv("CONFIG_NAME")` |
| **Default Settings** | [application.properties](cci:7://file:///Users/edwardblurock/git/WorkFlowProject/backend-data-manager/src/main/resources/application.properties:0:0-0:0) | `@Value("${property.name}")` |
| **JVM Memory/Ports** | [pom.xml](cci:7://file:///Users/edwardblurock/git/WorkFlowProject/pom.xml:0:0-0:0) (Jib Configuration) | Handled by Container |