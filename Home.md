SharePoint Version Settings and Trimming Process


Owned by [Will Ayrer](https://dexcom-it.atlassian.net/wiki/people/712020:ee39a796-bd53-48de-bf0c-1b6214566fc3?ref=confluence&src=profilecard)

Mar 25, 2025
1 min read

1 person viewed
[Karma Page Builder](https://dexcom-it.atlassian.net/wiki/plugins/servlet/ac/com.appanvil.aura.designer/dialog/editor?page.id=4517855249&space.key=ICS&content.id=4517855249&content.version=1&page.type=page&page.title=SharePoint%20Version%20Settings%20and%20Trimming%20Process&space.id=3088613629&content.type=page&user.isExternalCollaborator=false&page.version=1)Karma Page Builder
[Version history limits for document library and OneDrive overview - SharePoint in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/document-library-version-history-limits) 

The Dexcom tenant is already set to automatic versioning limits for new sites going forward from 10/2024. Large sites by storage that were created before 10/2024 need the automatic versioning setting applied to them, and the existing file versions trimmed to save storage space.

 

Trimming and automatic versioning setting process:

Generate the file versioning report for the site. The process is documented here: [Trim existing versions on site, library, or OneDrive - SharePoint in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/trim-versions#review-impact-by-running-what-if-analysis) 

The report is generated via SharePoint Online Management shell, using:



New-SPOSiteFileVersionExpirationReportJob -Identity https://contoso.sharepoint.com/sites/site1 -ReportUrl "https://contoso.sharepoint.com/sites/sitesassests/SiteNameVersionReport.csv"
This report can take days to run. You can check on it’s progress with: 



Get-SPOSiteFileVersionExpirationReportJobProgress -Identity https://contoso.sharepoint.com/sites/site1 -ReportUrl "https://contoso.sharepoint.com/sites/SiteAssets/SiteNameVersionReport.csv"
In general, not more than 5 of these report jobs should be run at once. Due to tenant throttling concerns.

Once the csv is complete, use the AnalyzeReportTemplate file: https://download.microsoft.com/download/b/f/e/bfed7844-b840-4854-8897-1272e914ccdd/AnalyzeReportFile_Template.xlsx 

This report will show the impact of trimming files on the site with the automatic versioning setting. 

Once this report is complete you can move on to triggering the file version trimming job:

[Tutorial: Queue a trim job - SharePoint in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/tutorial-queue-a-trim-job)  , using the “automatic” setting. Again, not more than 5 of these jobs should be run simultaneously.

Use: 



New-SPOSiteFileVersionBatchDeleteJob -Identity https://contoso.sharepoint.com/sites/site1 -Automatic
And you can check on the batch job’s progress with:



Get-SPOSiteFileVersionBatchDeleteJobProgress -Identity https://contoso.sharepoint.com/sites/site1
Depending on the size of the site, these trim jobs may take several days to complete.
