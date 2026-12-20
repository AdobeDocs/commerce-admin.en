---
title: Security scan
description: Learn how to run an enhanced security scan and monitor each of your Adobe Commerce and Magento Open Source sites.
exl-id: 87d4739f-496c-4e47-89a3-70d3969c0fdb
role: Admin
feature: Security, Site Management, Reporting
TQID: 'https://experienceleague.adobe.com/htuqRHD-ZLrN42IPAdZrEzbea8UirA0xS9eMcksZNQs'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 938d2364-5176-55ec-80f1-9415253e5e51
    internal-label: Site Management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Security scan

Monitor your Adobe Commerce and Magento Open Source sites for security risks and malware, and receive security updates and notifications.

- Gain insight into the real-time security status of your store.
- Receive suggestions based on best practices to help resolve issues.
- Schedule a security scan to run weekly, daily, or on demand.
- Run over 21,000 security tests to help identify potential malware.
- Access historical security reports that track and monitor the progress of your sites.
- Access the scan report that shows successful and failed checks, with any recommended actions.

The Security Scan Tool is available for free from the dashboard of your [Commerce/Magento account](../getting-started/commerce-account-create.md). For technical information, see [Setup the Security Scan Tool](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/launch/overview#set-up-the-security-scan-tool) in the _Commerce on Cloud Infrastructure Guide_.

![Security Scan Tool](./assets/magento-security-scan.png){width="600" zoomable="yes"}

## Workflow

To set up and configure the Security Scan Tool for your Adobe Commerce or Magento Open Source site, complete two steps:

1. [Set up your site for security scanning](#step-1-set-up-your-site-for-security-scanning)
2. [Configure automatic security scans](#step-2-configure-automatic-security-scans)

### Step 1: Set up your site for security scanning

1. From the Commerce home page, sign in to your [Commerce/Magento account](../getting-started/commerce-account-create.md).

2. Review and accept the terms for using the Security Scan Tool.

   1. In the left panel, choose **[!UICONTROL Security Scan]**.
   1. Click **[!UICONTROL Go to Security Scan]**.
   1. Read the **[!UICONTROL Terms and Conditions]**.
   1. Click **[!UICONTROL Agree]** to continue.

3. On the _[!UICONTROL Monitored Websites]_ page, click **[!UICONTROL +Add Site]**.

   If you have multiple sites with different domains, configure a separate scan for each domain.

   ![Monitored Sites](./assets/monitored-website.png){width="600" zoomable="yes"}

4. Verify your ownership of the site domain by generating and adding a confirmation code to the Security scan tool.

   The process for adding the confirmation code varies depending on the type of storefront you are using. Follow the steps for your storefront type.

>[!BEGINTABS]

>[!TAB Commerce storefront]

   1. Enter the **[!UICONTROL Site URL]** and **[!UICONTROL Site Name]**.
   1. Click **[!UICONTROL Generate Confirmation Code]**.
   1. Click **Copy** to copy your confirmation code to the clipboard.

      ![Generate Confirmation Code](./assets/scan-site1.png){width="400" zoomable="yes"}

   1. Log in to the Admin of your store as a user with full administrator privileges and do the following:

      1. In the _Admin_ sidebar, go to **[!UICONTROL Content]** > _[!UICONTROL Design]_ > **[!UICONTROL Configuration]**.
      1. Find your site in the list, and click **[!UICONTROL Edit]**.
      1. Expand ![Expansion selector](../assets/icon-display-expand.png) the **[!UICONTROL HTML Head]** section.
      1. Scroll down to **[!UICONTROL Scripts and Style Sheets]** and click in the text box at the end of any existing code. Paste the confirmation code into the text box.

         ![Scripts and Style Sheets](./assets/scan-paste-code.png){width="600" zoomable="yes"}

      1. When complete, click **[!UICONTROL Save Configuration]**.

   1. Return to the _[!UICONTROL Security Scan]_ page in your Commerce account, and click **[!UICONTROL Verify Confirmation Code]** to establish ownership of the domain.

>[!TAB PWA storefront]

   1. Enter the **[!UICONTROL Site URL]** and **[!UICONTROL Site Name]**.

   1. For **[!UICONTROL Confirmation Code]**, choose the `META Tag` option and then click **[!UICONTROL Generate Code]**.

   1. Click **[!UICONTROL Copy]** to copy the generated confirmation code META Tag to the clipboard.

      ![Generate Confirmation Code](./assets/scan-site2.png){width="400" zoomable="yes"}

   1. Go to the PWA Studio storefront project directory and do the following:

      1. Under the PWA Studio project directory, go to `packages > venia-concept > template.html`.
      1. Add the copied confirmation code (the generated META Tag) to the HTML head and save the changes.

         ![Copy Confirmation Code](./assets/code-pwa.png){width="600" zoomable="yes"}

      1. Go back to the PWA Studio CLI, and use yarn to install project dependencies and run the project build command.

         ```sh
         yarn install &&
         yarn build
         ```

      1. *In your Cloud project*, create a `pwa` folder and copy the content inside your storefront project's `dist` folder.

         ```sh
         mkdir pwa && cp -r <path to your storefront project>/dist/* pwa
         ```

      1. Use the Git CLI tool to stage, commit, and push these changes to your Cloud project.

         ```sh
         git add . &&
         git commit -m "Added storefront file bundles" &&
         git push origin
         ```

         After the build process completes, the changes will be deployed to your PWA storefront.

   1. Return to the _[!UICONTROL Security Scan]_ page in your Commerce account, and click **[!UICONTROL Verify Confirmation Code]** to establish ownership of the domain.

>[!TAB AEM Storefront]

   1. Enter the **[!UICONTROL Site URL]** and **[!UICONTROL Site Name]**.

   1. For **[!UICONTROL Confirmation Code]**, choose the `HTML Content` or `META Tag` option and then click **[!UICONTROL Generate Code]**.

   1. Click **[!UICONTROL Copy]** to copy the generated confirmation code to the clipboard.

      ![Generate Confirmation Code](./assets/scan-site3.png){width="400" zoomable="yes"}

   1. Go to the AEM storefront project directory and do the following:

      1. Under the AEM storefront project directory, go to `head.html`.
      1. Add the copied confirmation code (the generated HTML Content or META Tag) to `head.html` file and save the changes.
      
      >[!NOTE]
      >
      >Verification of site ownership works only if confirmation is added directly to the `head.html` file in the AEM storefront project directory. It cannot be added through webpage editing tools like Document Authoring or the Universal Editor.

       ![Copy Confirmation Code](./assets/code-aem.png){width="600" zoomable="yes"}

   1. Use the Git CLI tool to stage, commit, and push these changes to your project repository.

      ```sh
      git add . &&
      git commit -m "Added security scan confirmation code" &&
      git push origin
      ```

      After the build process completes, the changes will be deployed to your AEM store front.

   1. Return to the _[!UICONTROL Security Scan]_ page in your Commerce account, and click **[!UICONTROL Verify Confirmation Code]** to establish ownership of the domain.

>[!ENDTABS]

### Step 2: Configure automatic security scans

1. After successfully verifying site ownership, configure the **[!UICONTROL Set Automatic Security Scan]** options for one of the following types:

   **Scan Weekly (recommended)**:

   Choose the **[!UICONTROL Week Day]**, **[!UICONTROL Time]**, and **[!UICONTROL Time Zone]** that the scan is to take place each week.

   By default, the scan is scheduled to begin each week at midnight Saturday, UTC, and continue through early Sunday.

   ![Scan Weekly](./assets/scan-weekly.png){width="500" zoomable="yes"}

   **Scan Daily**:

   Choose the **[!UICONTROL Time]**, and **[!UICONTROL Time Zone]** that the scan is to take place each day.

   By default, the scan is scheduled to begin each day at midnight, UTC.

   ![Scan Daily](./assets/scan-daily.png){width="500" zoomable="yes"}

1. Enter the **[!UICONTROL Email Address]** where you want to receive notifications of completed scans and security updates.

>![!NOTE]
>
>Only the account that set up a site’s scan can view its reports in the [Security Scan dashboard](https://account.magento.com/scanner/websites/grid/). Other users can set up their own scans to view reports online. To share scan reports by email, specify the recipients in the **[!UICONTROL Receive report notifications and security updates at]** field when configuring the automatic scan.

    ![Email Address](./assets/scan-notification-email.png){width="400" zoomable="yes"}

1. When complete, click **[!UICONTROL Submit]**.

    After the ownership of the domain is verified, the site appears in the Monitored Websites list of your Commerce account.

1. If you have multiple websites with different domains, repeat this process to set up a security scan for each.

## Manage scan failures

The Security Scan Tool allows you to manage scan failures directly from the report view. You can mark specific scan failures as false positives and exclude them from your risk score.

### Benefits of managing scan failures

Managing scan failures helps you maintain a more accurate security overview of your store by:

- Reducing false positives in your security reports.
- Focusing on relevant security issues that need attention.
- Maintaining a clearer view of your store's true security status.
- Eliminating the need to contact support for known false positives.
- Saving time by self-managing scan failures that you have already investigated.

Common scenarios where you might want to mark a scan failure as a false positive include:

- When you have already applied a security patch that the scan tool has not detected.
- When a detected issue is not applicable to your specific store configuration.
- When you have implemented an alternative security measure that addresses the concern.
- When the scan failure is based on a configuration that you have intentionally set for your business needs.

### Ignore scan failures

To manage scan failures that you have identified as false positives, follow these steps:

1. From the _[!UICONTROL Monitored Websites]_ page, click **[!UICONTROL View Report]** for the site you want to manage.

1. In the report view, locate the failed scan you want to mark as a false positive.

1. Click **[!UICONTROL Ignore]** for the specific scan failure.

   ![Ignore scan failures](assets/security-scan-ignore-failure.png){width="600" zoomable="yes"}

1. Click **[!UICONTROL Apply Changes]** to save your selection.

The ignored scan failure moves to the _[!UICONTROL Ignored Results]_ section and is excluded from your risk score.

### Stop ignoring scan failures

If you need to restore a previously ignored scan failure to your active monitoring, follow these steps:

1. In the report view, scroll to the _[!UICONTROL Ignored Results]_ section.

1. Click **[!UICONTROL Stop Ignoring]** for the scan failure you want to restore.

   ![Unignore scan failures](assets/security-scan-stop-ignoring-failure.png){width="600" zoomable="yes"}

1. Click **[!UICONTROL Apply Changes]** to save your selection.

The scan failure moves back to the _[!UICONTROL Failed Scans]_ section and is included in your risk score.

### View ignored scan failures

Ignored results appear in a separate section of the report, and the risk score is automatically updated to reflect only active scan failures. You can manage multiple scan failures at once by selecting multiple items before applying changes.

![View ignored scan failures](assets/security-scan-view-ignored-failures.png){width="600" zoomable="yes"}
