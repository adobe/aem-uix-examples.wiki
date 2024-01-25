This is a UI extensibility extension that demonstrates how to use the [Adobe I/O App Builder](https://developer.adobe.com/app-builder/docs/overview/) to
export [Content Fragments](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=en), created in Adobe Experience Manager as a Cloud Service (AEM), 
to Adobe Target (Target). They can then be used as offers in Target activities, to test and personalize experiences at scale.

> **CAUTION**: This extension is intended to be used with AEM as a Cloud Service and Target Standard/Premium. 
> It is not compatible with AEM 6.5 and Target Classic.

##  AEM Instance Setup

[Integrate with Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target.html?lang=en)

[Add the Cloud Configuration](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=en#add-the-cloud-configuration)

[Add the Legacy Configuration](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=en#add-the-legacy-configuration)


## Available Actions

[Exporting a Content Fragment to Adobe Target](https://github.com/adobe/aem-uix-examples/wiki/Exporting-Content-Fragments-to-Adobe-Target#exporting-a-content-fragment-to-adobe-target)

Use your Content Fragments in Adobe Target
And also Delete a Content Fragment already exported to Adobe Target

Content Fragments can be exported to the default workspace in Adobe Target, or to user-defined workspaces for Adobe Target.

> **NOTE**:
The Adobe Target workspaces do not exist in Adobe Target itself. They are defined and managed in Adobe IMS (Identity Management System), then selected for usage across solutions using Adobe Developer Console.


> **NOTE**:
> Adobe Target workspaces can be used to allow members of an organization (group) to create and manage offers and activities for this organization only; without giving access to other users. For example, country-specific organizations within a global concern.


## Exporting a Content Fragment to Adobe Target

> **CAUTION**
For media assets, such as images, only a reference is exported to Target. The asset itself remains stored in AEM Assets and is delivered from the AEM publish instance.

Due to this the Content Fragment, with all related assets, must be published before exporting to Target.