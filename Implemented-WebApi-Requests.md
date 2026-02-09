This page will list all implemented WebApi requests.

The base for the to-be-implemented requests are the MSDN references for [actions](https://msdn.microsoft.com/en-us/library/mt607829.aspx) and [functions](https://msdn.microsoft.com/de-de/library/mt607866.aspx).

At this point of time, the following requests are implemented and can be executed:

# Functions

## [CalculateRollupField](https://msdn.microsoft.com/en-us/library/mt718083.aspx)
Calculates the value of a rollup attribute. 
## [CalculateTotalTimeIncident](https://msdn.microsoft.com/en-us/library/mt593054.aspx)
Calculates the total time, in minutes, that you used while you worked on an incident (case). 
## [CheckIncomingEmail](https://msdn.microsoft.com/en-us/library/mt683529.aspx)
Check whether the incoming email message is relevant to the Microsoft Dynamics 365 system. 
## [CheckPromoteEmail](https://msdn.microsoft.com/en-us/library/mt593013.aspx)
Contains the data that is needed to check whether the incoming email message should be promoted to the Microsoft Dynamics 365 system. 
## [DownloadReportDefinition](https://msdn.microsoft.com/en-us/library/mt607800.aspx)
Downloads a report definition. 
## [ExpandCalendar](https://msdn.microsoft.com/en-us/library/mt607824.aspx)
Converts the calendar rules to an array of available time blocks for the specified period. 
## [ExportFieldTranslation](https://msdn.microsoft.com/en-us/library/mt593047.aspx)
Exports localizable fields values to a compressed file. 
## [FetchXmlToQueryExpression](https://msdn.microsoft.com/en-us/library/mt491169.aspx)
Converts a query in FetchXML to a QueryExpression. 
## [FindParentResourceGroup](https://msdn.microsoft.com/en-us/library/mt683530.aspx)
Finds a parent resource group (scheduling group) for the specified resource groups (scheduling groups).
## [GetAllTimeZonesWithDisplayName](https://msdn.microsoft.com/en-us/library/mt593004.aspx)
Retrieves all the time zone definitions for the specified locale and to return only the display name attribute. 
## [GetDefaultPriceLevel](https://msdn.microsoft.com/en-us/library/mt608119.aspx)
Retrieves the default price level (price list) for the current user based on the user’s territory relationship with the price level. 
## [GetDistinctValuesImportFile](https://msdn.microsoft.com/en-us/library/mt622422.aspx)
Retrieves distinct values from the parse table for a column in the source file that contains list values. 
## [GetHeaderColumnsImportFile](https://msdn.microsoft.com/en-us/library/mt622408.aspx)
Retrieves the source-file column headings; or retrieve the system-generated column headings if the source file does not contain column headings. 
## [GetQuantityDecimal](https://msdn.microsoft.com/en-us/library/mt683531.aspx)
Gets the quantity decimal value of a product for the specified entity in the target. 
## [GetReportHistoryLimit](https://msdn.microsoft.com/en-us/library/mt607697.aspx)
Retrieves the history limit for a report. 
## [GetTimeZoneCodeByLocalizedName](https://msdn.microsoft.com/en-us/library/mt607644.aspx)
Retrieves the time zone code for the specified localized time zone name. 
## [GetValidManyToMany](https://msdn.microsoft.com/en-us/library/mt608131.aspx)
Retrieves a list of all the entities that can participate in a Many-to-Many entity relationship. 
## [GetValidReferencedEntities](https://msdn.microsoft.com/en-us/library/mt608031.aspx)
Retrieves a list of entity logical names that are valid as the primary entity (one) from the specified entity in a one-to-many relationship. 
## [GetValidReferencingEntities](https://msdn.microsoft.com/en-us/library/mt592992.aspx)
Retrieves the set of entities that are valid as the related entity (many) to the specified entity in a one-to-many relationship. 
## [IncrementKnowledgeArticleViewCount](https://msdn.microsoft.com/en-us/library/mt683532.aspx)
Increments the per day view count of a knowledge article record.
## [InitializeFrom](https://msdn.microsoft.com/en-us/library/mt683533.aspx)
Initializes a new record from an existing record.
## [IsComponentCustomizable](https://msdn.microsoft.com/en-us/library/mt607606.aspx)
Determines whether a solution component is customizable. 
## [IsDataEncryptionActive](https://msdn.microsoft.com/en-us/library/mt607678.aspx)
Determines whether data encryption is currently running (active or inactive). 
## [IsValidStateTransition](https://msdn.microsoft.com/en-us/library/mt683534.aspx)
Validates the state transition.
## [QueryMultipleSchedules](https://msdn.microsoft.com/en-us/library/mt683535.aspx)
Searches multiple resources for available time block that matches the specified parameters.
## [QuerySchedule](https://msdn.microsoft.com/en-us/library/mt608100.aspx)
Searches the specified resource for an available time block that matches the specified parameters. 
## [RetrieveAbsoluteAndSiteCollectionUrl](https://msdn.microsoft.com/en-us/library/mt622429.aspx)
Retrieves the absolute URL and the site collection URL for a SharePoint location record in Microsoft Dynamics 365. 
## [RetrieveActivePath](https://msdn.microsoft.com/en-us/library/mt491171.aspx)
TODO: RetrieveActivePath Function Description (No Joke, MS description)
## [RetrieveAllChildUsersSystemUser](https://msdn.microsoft.com/en-us/library/mt607682.aspx)
Retrieves the collection of users that report to the specified system user (user). 
## [RetrieveAllEntities](https://msdn.microsoft.com/en-us/library/mt683536.aspx)
Retrieves metadata information about all the entities. 
## [RetrieveApplicationRibbon](https://msdn.microsoft.com/en-us/library/mt607503.aspx)
Retrieve the data that defines the content and behavior of the application ribbon. 

### Example
```JS
WebApiClient.Execute(WebApiClient.Requests.RetrieveApplicationRibbonRequest)
.then(r => console.dir(r.CompressedApplicationRibbonXml))
```

CompressedApplicationRibbonXml is the base64 string representation of a zip file which contains the application ribbon xml 👍 

## [RetrieveAuditPartitionList](https://msdn.microsoft.com/en-us/library/mt593106.aspx)
Retrieves the list of database partitions that are used to store audited history data. 
## [RetrieveAvailableLanguages](https://msdn.microsoft.com/en-us/library/mt607635.aspx)
Retrieves the list of language packs that are installed and enabled on the server. 
## [RetrieveBusinessHierarchyBusinessUnit](https://msdn.microsoft.com/en-us/library/mt607489.aspx)
Retrieves all business units from the business unit hierarchy. 
## [RetrieveByGroupResource](https://msdn.microsoft.com/en-us/library/mt607979.aspx)
Retrieves all resources that are related to the specified resource group 
## [RetrieveByResourceResourceGroup](https://msdn.microsoft.com/en-us/library/mt607881.aspx)
Retrieves the resource groups (scheduling groups) that contain the specified resource. 
## [RetrieveByResourcesService](https://msdn.microsoft.com/en-us/library/mt491172.aspx)
Retrieve the collection of services that are related to the specified set of resources.
## [RetrieveByTopIncidentProductKbArticle](https://msdn.microsoft.com/en-us/library/mt607560.aspx)
Retrieves the top-ten articles about a specified product from the knowledge base of articles for the organization 
## [RetrieveByTopIncidentSubjectKbArticle](https://msdn.microsoft.com/en-us/library/mt608058.aspx)
Retrieves the top-ten articles about a specified subject from the knowledge base of articles for your organization. 
## [RetrieveCurrentOrganization](https://msdn.microsoft.com/en-us/library/mt608120.aspx)
Retrieve information about the current organization. 

### Example
```JavaScript
var request = WebApiClient.Requests.RetrieveCurrentOrganizationRequest.with({ urlParams: { AccessType: "Microsoft.Dynamics.CRM.EndpointAccessType'Internet'" } });

WebApiClient.Execute(request)
.then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [RetrieveDataEncryptionKey](https://msdn.microsoft.com/en-us/library/mt608110.aspx)
Retrieves the data encryption key value. 
## [RetrieveDependenciesForDelete](https://msdn.microsoft.com/en-us/library/mt607985.aspx)
Retrieves a collection of dependency records that describe any solution components that would prevent a solution component from being deleted.

### Example
```JavaScript
var request = WebApiClient.Requests.RetrieveDependenciesForDeleteRequest
    .with({
        urlParams: {
            ObjectId: "31089fd8-596a-47be-9c9c-3ff82c7a8f8c", // in our case, this is the value of the plugintypeid
            ComponentType: 90 // 90 is 'plugintype'
        }
    });

WebApiClient.Execute(request)
.then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [RetrieveDependenciesForUninstall](https://msdn.microsoft.com/en-us/library/mt607791.aspx)
Retrieves a list of the solution component dependencies that can prevent you from uninstalling a managed solution. 
## [RetrieveDependentComponents](https://msdn.microsoft.com/en-us/library/mt593045.aspx)
Retrieves a list dependencies for solution components that directly depend on a solution component. 
### Example
```JavaScript
var request = WebApiClient.Requests.RetrieveDependentComponentsRequest
    .with({
        urlParams: {
            ObjectId: "31089fd8-596a-47be-9c9c-3ff82c7a8f8c", // in our case, this is the value of the plugintypeid
            ComponentType: 90 // 90 is 'plugintype'
        }
    });

WebApiClient.Execute(request)
.then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [RetrieveDeploymentLicenseType](https://msdn.microsoft.com/en-us/library/mt593056.aspx)
Retrieves the type of license for a deployment of Microsoft Dynamics 365. 
## [RetrieveDeprovisionedLanguages](https://msdn.microsoft.com/en-us/library/mt607656.aspx)
Retrieves a list of language packs that are installed on the server that have been disabled. 
## [RetrieveDuplicates](https://msdn.microsoft.com/en-us/library/mt683537.aspx)
Detects and retrieves duplicates for a specified record.
## [RetrieveEntityChanges](https://msdn.microsoft.com/en-us/library/mt491170.aspx)
Retrieve the changes for an entity. 
## [RetrieveEntityRibbon](https://msdn.microsoft.com/en-us/library/mt607698.aspx)
Retrieves ribbon definitions for an entity. 
## [RetrieveExchangeAppointments](https://msdn.microsoft.com/en-us/library/mt491173.aspx)
Retrieves the appointments for the current user for a specific date range from the exchange web service. 
## [RetrieveExchangeRate](https://msdn.microsoft.com/en-us/library/mt607795.aspx)
Retrieves the exchange rate. 
## [RetrieveFilteredForms](https://msdn.microsoft.com/en-us/library/mt491174.aspx)
Retrieves the entity forms that are available for a specified user. 
## [RetrieveFormattedImportJobResults](https://msdn.microsoft.com/en-us/library/mt607487.aspx)
Retrieves the formatted results from an import job. 
## [RetrieveInstalledLanguagePacks](https://msdn.microsoft.com/en-us/library/mt607696.aspx)
Retrieves the list of language packs that are installed on the server. 
## [RetrieveInstalledLanguagePackVersion](https://msdn.microsoft.com/en-us/library/mt608102.aspx)
Retrieves the version of an installed language pack. 
## [RetrieveLicenseInfo](https://msdn.microsoft.com/en-us/library/mt607844.aspx)
Retrieves the number of used and available licenses for a deployment of Microsoft Dynamics 365. 
## [RetrieveLocLabels](https://msdn.microsoft.com/en-us/library/mt683538.aspx)
Retrieves localized labels for a limited set of entity attributes.

### Example
```JavaScript
var viewId = "31089fd8-596a-47be-9c9c-3ff82c7a8f8c";
var request = WebApiClient.Requests.RetrieveLocLabelsRequest
    .with({
        urlParams: {
            EntityMoniker: "{'@odata.id':'savedqueries(" + viewId + ")'}",
            AttributeName: "'name'",
            IncludeUnpublished: true
        }
    });

WebApiClient.Execute(request)
.then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [RetrieveMailboxTrackingFolders](https://msdn.microsoft.com/en-us/library/mt592988.aspx)
Retrieves folder-level tracking rules for a mailbox. 
## [RetrieveMembersBulkOperation](https://msdn.microsoft.com/en-us/library/mt622412.aspx)
Retrieves the members of a bulk operation. 
## [RetrieveMissingComponents](https://msdn.microsoft.com/en-us/library/mt607580.aspx)
Retrieves a list of missing components in the target organization. 
## [RetrieveMissingDependencies](https://msdn.microsoft.com/en-us/library/mt607972.aspx)
Retrieves any required solution components that are not included in the solution. 
## [RetrieveOrganizationResources](https://msdn.microsoft.com/en-us/library/mt607527.aspx)
Retrieves the resources that are used by an organization. 
## [RetrieveParentGroupsResourceGroup](https://msdn.microsoft.com/en-us/library/mt607818.aspx)
Retrieves the collection of the parent resource groups of the specified resource group (scheduling group). 
## [RetrieveParsedDataImportFile](https://msdn.microsoft.com/en-us/library/mt607594.aspx)
Retrieves the data from the parse table.
## [RetrievePersonalWall](https://msdn.microsoft.com/en-us/library/mt607613.aspx)
Retrieves pages of posts, including comments for each post, for all records that the calling user is following. 
## [RetrievePrincipalAccess](https://msdn.microsoft.com/en-us/library/mt683539.aspx)
Retrieves the access rights of the specified security principal (team or user) to the specified record.

### Example
Below code can be used when being on the form of an account record and pasting first WebApiClient and then this example into the browser console:

```JavaScript
var request = WebApiClient.Requests.RetrievePrincipalAccessRequest.with({
    entityName: "systemuser", 
    entityId: Xrm.Page.context.getUserId().replace("{","").replace("}",""), 
    urlParams: { 
        Target:'{"@odata.id":"accounts(' + Xrm.Page.data.entity.getId().replace("{","").replace("}","") + ')"}' 
    }
});


WebApiClient.Execute(request)
.then(function(result){
    console.log(result);
});
```

## [RetrievePrincipalAttributePrivileges](https://msdn.microsoft.com/en-us/library/mt607755.aspx)
Retrieves all the secured attribute privileges a user or team has through direct or indirect (through team membership) associations with the FieldSecurityProfile entity. 

### Example
Below code can be used when being on the form of an account record and pasting first WebApiClient and then this example into the browser console:

```JavaScript
var request = WebApiClient.Requests.RetrievePrincipalAttributePrivilegesRequest.with({
    entityName: "systemuser", 
    entityId: Xrm.Page.context.getUserId().replace("{","").replace("}","")
});


WebApiClient.Execute(request)
.then(function(result){
    console.log(result);
});
```

## [RetrievePrincipalSyncAttributeMappings](https://msdn.microsoft.com/en-us/library/mt593098.aspx)
For internal use only.
## [RetrievePrivilegeSet](https://msdn.microsoft.com/en-us/library/mt622426.aspx)
Retrieves the set of privileges defined in the system. 
## [RetrieveProcessInstances](https://msdn.microsoft.com/en-us/library/mt491175.aspx)
TODO: RetrieveProcessInstances Function Description (By MS)
## [RetrieveProductProperties](https://msdn.microsoft.com/en-us/library/mt607701.aspx)
Retrieve all the property instances (dynamic property instances) for a product added to an opportunity, quote, order, or invoice. 
## [RetrieveProvisionedLanguagePackVersion](https://msdn.microsoft.com/en-us/library/mt593074.aspx)
Retrieves the version of a provisioned language pack. 
## [RetrieveProvisionedLanguages](https://msdn.microsoft.com/en-us/library/mt607900.aspx)
Retrieves the list of provisioned languages. 
## [RetrieveRecordWall](https://msdn.microsoft.com/en-us/library/mt683540.aspx)
Retrieves pages of posts, including comments for each post, for a specified record. 
## [RetrieveRequiredComponents](https://msdn.microsoft.com/en-us/library/mt607927.aspx)
Retrieves a collection of solution components that are required for a solution component. 
## [RetrieveRolePrivilegesRole](https://msdn.microsoft.com/en-us/library/mt607997.aspx)
Retrieves the privileges that are assigned to the specified role. 
## [RetrieveSubGroupsResourceGroup](https://msdn.microsoft.com/en-us/library/mt607604.aspx)
Retrieves the collection of child resource groups from the specified resource group. 
## [RetrieveTeamPrivileges](https://msdn.microsoft.com/en-us/library/mt608036.aspx)
Retrieves the privileges for a team. 
## [RetrieveTimestamp](https://msdn.microsoft.com/en-us/library/mt607518.aspx)
Retrieves a time stamp for the metadata. 
## [RetrieveUnpublishedMultiple](https://msdn.microsoft.com/en-us/library/mt683541.aspx)
Retrieves a collection of unpublished organization-owned records that satisfy the specified query criteria. 
## [RetrieveUserPrivileges](https://msdn.microsoft.com/en-us/library/mt607996.aspx)
Retrieves the privileges a system user (user) has through his or her roles in the specified business unit. 
## [RetrieveUserQueues](https://msdn.microsoft.com/en-us/library/mt607579.aspx)
Retrieves all private queues of a specified user and optionally all public queues. 
## [RetrieveVersion](https://msdn.microsoft.com/en-us/library/mt593041.aspx)
Retrieves the version number of the Microsoft Dynamics 365 Server. 
## [Rollup](https://msdn.microsoft.com/en-us/library/mt491176.aspx)
Retrieves all the entity records that are related to the specified record. 
## [Search](https://msdn.microsoft.com/en-us/library/mt608029.aspx)
Searches for available time slots that fulfill the specified appointment request. 
## [SearchByBodyKbArticle](https://msdn.microsoft.com/en-us/library/mt683542.aspx)
Searches for knowledge base articles that contain the specified body text.
## [SearchByKeywordsKbArticle](https://msdn.microsoft.com/en-us/library/mt683543.aspx)
Searches for knowledge base articles that contain the specified keywords.
## [SearchByTitleKbArticle](https://msdn.microsoft.com/en-us/library/mt683544.aspx)
Searches for knowledge base articles that contain the specified title. 
## [ValidateRecurrenceRule](https://msdn.microsoft.com/en-us/library/mt683545.aspx)
Validates a rule for a recurring appointment. 
## [WhoAmI](https://msdn.microsoft.com/en-us/library/mt607925.aspx)
Retrieves the system user ID for the currently logged on user or the user under whose context the code is running. 

### Example
```JavaScript
var request = WebApiClient.Requests.WhoAmIRequest;

WebApiClient.Execute(request)
    .then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```

# Actions

## [AddItemCampaign](https://msdn.microsoft.com/en-us/library/mt607569.aspx)
Adds an item to a campaign.
## [AddItemCampaignActivity](https://msdn.microsoft.com/en-us/library/mt607559.aspx)
Adds an item to a campaign activity. 
## [AddListMembersList](https://msdn.microsoft.com/en-us/library/mt607641.aspx)
Adds members to a list. 
## [AddMemberList](https://msdn.microsoft.com/en-us/library/mt607495.aspx)
Adds a member to a list (marketing list). 
## [AddMembersTeam](https://msdn.microsoft.com/en-us/library/mt607496.aspx)
Adds members to a team. 
## [AddPrincipalToQueue](https://msdn.microsoft.com/en-us/library/mt593089.aspx)
Adds the specified principal to the list of queue members. 
## [AddPrivilegesRole](https://msdn.microsoft.com/en-us/library/mt607862.aspx)
Adds a set of existing privileges to an existing role. 
## [AddRecurrence](https://msdn.microsoft.com/en-us/library/mt607566.aspx)
Adds recurrence information to an existing appointment. 
## [AddSolutionComponent](https://msdn.microsoft.com/en-us/library/mt593057.aspx)
Adds a solution component to an unmanaged solution. 

### Example
```JavaScript
var request = WebApiClient.Requests.AddSolutionComponentRequest.with({
	payload: {
		ComponentId: "[ComponentId]",
		ComponentType: 61, // Gather this from below
		SolutionUniqueName: "[SolutionUniqueName]",
		AddRequiredComponents: false
	}
});

WebApiClient.Execute(request)
.then(console.dir)
.catch(console.dir);
```

Component Types:
```CSharp
public enum componenttype
{
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Entity = 1,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Attribute = 2,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Relationship = 3,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	AttributePicklistValue = 4,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	AttributeLookupValue = 5,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ViewAttribute = 6,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	LocalizedLabel = 7,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RelationshipExtraCondition = 8,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	OptionSet = 9,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	EntityRelationship = 10,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	EntityRelationshipRole = 11,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	EntityRelationshipRelationships = 12,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ManagedProperty = 13,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	EntityKey = 14,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Role = 20,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RolePrivilege = 21,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	DisplayString = 22,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	DisplayStringMap = 23,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Form = 24,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Organization = 25,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SavedQuery = 26,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Workflow = 29,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Report = 31,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ReportEntity = 32,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ReportCategory = 33,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ReportVisibility = 34,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	Attachment = 35,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	EmailTemplate = 36,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ContractTemplate = 37,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	KBArticleTemplate = 38,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	MailMergeTemplate = 39,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	DuplicateRule = 44,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	DuplicateRuleCondition = 45,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	EntityMap = 46,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	AttributeMap = 47,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RibbonCommand = 48,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RibbonContextGroup = 49,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RibbonCustomization = 50,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RibbonRule = 52,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RibbonTabToCommandMap = 53,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RibbonDiff = 55,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SavedQueryVisualization = 59,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SystemForm = 60,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	WebResource = 61,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SiteMap = 62,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ConnectionRole = 63,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	FieldSecurityProfile = 70,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	FieldPermission = 71,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	PluginType = 90,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	PluginAssembly = 91,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SDKMessageProcessingStep = 92,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SDKMessageProcessingStepImage = 93,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ServiceEndpoint = 95,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RoutingRule = 150,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	RoutingRuleItem = 151,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SLA = 152,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SLAItem = 153,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ConvertRule = 154,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	ConvertRuleItem = 155,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	HierarchyRule = 65,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	MobileOfflineProfile = 161,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	MobileOfflineProfileItem = 162,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	SimilarityRule = 165,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	CustomControl = 66,
	
	[System.Runtime.Serialization.EnumMemberAttribute()]
	CustomControlDefaultConfig = 68,
}
```

## [AddToQueue](https://msdn.microsoft.com/en-us/library/mt607880.aspx)
Moves an entity record from a source queue to a destination queue.

###  Example
```JavaScript
var request = WebApiClient.Requests.AddToQueueRequest
    .with({
        entityId: "56ae8258-4878-e511-80d4-00155d2a68d1",
        payload: {
            Target: {
                activityid: "59ae8258-4878-e511-80d4-00155d2a68d1",
                "@odata.type": "Microsoft.Dynamics.CRM.letter"
            }
        }
    });

WebApiClient.Execute(request)
    .then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [AddUserToRecordTeam](https://msdn.microsoft.com/en-us/library/mt607951.aspx)
Adds a user to the auto created access team for the specified record. 
## [ApplyRecordCreationAndUpdateRule](https://msdn.microsoft.com/en-us/library/mt608069.aspx)
Applies record creation and update rules to activities in 365 created as a result of the integration with external applications. 
## [ApplyRoutingRule](https://msdn.microsoft.com/en-us/library/mt608125.aspx)
Applies the active routing rule to an incident. 
## [AutoMapEntity](https://msdn.microsoft.com/en-us/library/mt607766.aspx)
Generates a new set of attribute mappings based on the metadata. 
## [Book](https://msdn.microsoft.com/en-us/library/mt718079.aspx)
Schedules or "books" an appointment, recurring appointment, or service appointment (service activity). 
## [BulkDelete](https://msdn.microsoft.com/en-us/library/mt491158.aspx)
Submits a bulk delete job that deletes selected records in bulk. This job runs asynchronously in the background without blocking other activities.
## [BulkDetectDuplicates](https://msdn.microsoft.com/en-us/library/mt491162.aspx)
Submits an asynchronous system job that detects and logs multiple duplicate records.
## [CalculateActualValueOpportunity](https://msdn.microsoft.com/en-us/library/mt607988.aspx)
Calculates the value of an opportunity that is in the "Won" state. 
## [CalculatePrice](https://msdn.microsoft.com/en-us/library/mt608012.aspx)
Calculates price in an opportunity, quote, order, and invoice.
## [CanBeReferenced](https://msdn.microsoft.com/en-us/library/mt593059.aspx)
Checks whether the specified entity can be the primary entity (one) in a one-to-many relationship. 
## [CanBeReferencing](https://msdn.microsoft.com/en-us/library/mt607578.aspx)
Checkes whether an entity can be the referencing entity in a one-to-many relationship. 
## [CancelContract](https://msdn.microsoft.com/en-us/library/mt607610.aspx)
Cancels a contract. 
## [CancelSalesOrder](https://msdn.microsoft.com/en-us/library/mt607587.aspx)
Cancels a sales order. 
## [CanManyToMany](https://msdn.microsoft.com/en-us/library/mt607577.aspx)
Checks whether an entity can participate in a many-to-many relationship. 
## [CloneAsPatch](https://msdn.microsoft.com/en-us/library/mt607802.aspx)
Creates a solution patch from a managed or unmanaged solution.
## [CloneAsSolution](https://msdn.microsoft.com/en-us/library/mt607806.aspx)
Creates a new copy of an unmanged solution that contains the original solution plus all of its patches.
## [CloneContract](https://msdn.microsoft.com/en-us/library/mt607895.aspx)
Copies an existing contract and its line items. 
## [CloneMobileOfflineProfile](https://msdn.microsoft.com/en-us/library/mt718080.aspx)
For internal use only. 
## [CloneProduct](https://msdn.microsoft.com/en-us/library/mt608030.aspx)
Copies an existing product family, product, or bundle under the same parent record. 
## [CloseIncident](https://msdn.microsoft.com/en-us/library/mt607498.aspx)
Closes an incident (case).

Example:
```javascript
const closeRequest = context.WebApiClient.Requests.CloseIncidentRequest.with({
                payload: {
                    IncidentResolution: {
                        "incidentid@odata.bind": `/incidents(your-incident-id)`,
                        subject: "Title for the incident resolution",
                        timespent: 60, //minutes it took for solving
                        description: "We solved it by..."
                    },
                    Status: 5 // Set to solved
                }
            });

            return context.WebApiClient.Execute(closeRequest)
            .then(...)
            .catch(...);
```
## [CloseQuote](https://msdn.microsoft.com/en-us/library/mt607685.aspx)
Closes a quote. 

Example:

```javascript
var request = WebApiClient.Requests.CloseQuoteRequest
    .with({
        payload: {
            QuoteClose: {
                "quoteid@odata.bind": "quotes(your-quote-id)",
                "@odata.type": "Microsoft.Dynamics.CRM.quoteclose"
            },
            Status: 3
        }
    });

WebApiClient.Execute(request)
    .then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [CompoundUpdateDuplicateDetectionRule](https://msdn.microsoft.com/en-us/library/mt608088.aspx)
Updates a duplicate rule (duplicate detection rule) and its related duplicate rule conditions. 
## [ConvertOwnerTeamToAccessTeam](https://msdn.microsoft.com/en-us/library/mt607749.aspx)
Converts a team of type owner to a team of type access. 
## [ConvertProductToKit](https://msdn.microsoft.com/en-us/library/mt607933.aspx)
Converts a product to a kit. 
## [ConvertQuoteToSalesOrder](https://msdn.microsoft.com/en-us/library/mt607842.aspx)
Converts a quote to a sales order. 
## [ConvertSalesOrderToInvoice](https://msdn.microsoft.com/en-us/library/mt607736.aspx)
Converts a sales order to an invoice. 
## [CopyCampaign](https://msdn.microsoft.com/en-us/library/mt607820.aspx)
Copies a campaign. 
## [CopyCampaignResponse](https://msdn.microsoft.com/en-us/library/mt607655.aspx)
Creates a copy of a campaign response
## [CopyDynamicListToStatic](https://msdn.microsoft.com/en-us/library/mt593064.aspx)
Creates a static list from the specified dynamic list and add the members that satisfy the dynamic list query criteria to the static list. 
## [CopyMembersList](https://msdn.microsoft.com/en-us/library/mt607620.aspx )
Copies the members from the source list to the target list without creating duplicates. 
## [CopySystemForm](https://msdn.microsoft.com/en-us/library/mt608044.aspx)
Creates a new entity form that is based on an existing entity form. 
## [CreateActivitiesList](https://msdn.microsoft.com/en-us/library/mt607931.aspx)
Creates a quick campaign to distribute an activity to members of a list (marketing list). 
## [CreateCustomerRelationships](https://msdn.microsoft.com/en-us/library/mt491161.aspx)
Creates a new customer lookup attribute, and optionally, to add it to a specified unmanaged solution.
## [CreateException](https://msdn.microsoft.com/en-us/library/mt593100.aspx)
Creates an exception for the recurring appointment instance. 
## [CreateInstance](https://msdn.microsoft.com/en-us/library/mt608070.aspx)
Creates future unexpanded instances for the recurring appointment master. 
## [CreateKnowledgeArticleTranslation](https://msdn.microsoft.com/en-us/library/mt607622.aspx)
Creates translation of a knowledge article instance.
## [CreateKnowledgeArticleVersion](https://msdn.microsoft.com/en-us/library/mt607825.aspx)
Creates a major or minor version of a knowledge article instance.
## [CreateWorkflowFromTemplate](https://msdn.microsoft.com/en-us/library/mt622404.aspx)
Creates a workflow (process) from a workflow template. 
## [DeleteAndPromote](https://msdn.microsoft.com/en-us/library/mt607488.aspx)
Replaces managed solution (A) plus all of its patches with managed solution (B) that is the clone of (A) and all of its patches.
## [DeleteAuditData](https://msdn.microsoft.com/en-us/library/mt607758.aspx)
Deletes all audit data records up until a specified end date. 
## [DeleteOpenInstances](https://msdn.microsoft.com/en-us/library/mt608051.aspx)
Deletes instances of a recurring appointment master that have an “Open” state. 
## [DeleteOptionValue](https://msdn.microsoft.com/en-us/library/mt607754.aspx)
Deletes an option value in a global or local option set. 
## [DeliverIncomingEmail](https://msdn.microsoft.com/en-us/library/mt607515.aspx)
Creates an email activity record from an incoming email message. 
## [DeliverPromoteEmail](https://msdn.microsoft.com/en-us/library/mt608033.aspx)
Creates an email activity record from the specified email message 
## [DeprovisionLanguage](https://msdn.microsoft.com/en-us/library/mt608078.aspx)
Deprovisions a language. 
## [DistributeCampaignActivity](https://msdn.microsoft.com/en-us/library/mt607926.aspx)
Creates a bulk operation that distributes a campaign activity. 
## [ExecuteWorkflow](https://msdn.microsoft.com/en-us/library/mt491159.aspx)
Executes a workflow.
## [ExportMappingsImportMap](https://msdn.microsoft.com/en-us/library/mt622402.aspx)
Exports a data map as an XML formatted data. 
## [ExportSolution](https://msdn.microsoft.com/en-us/library/mt607590.aspx)
Exports a solution. 
## [ExportTranslation](https://msdn.microsoft.com/en-us/library/mt608097.aspx)
Exports all translations for a specific solution to a compressed file. 
## [FulfillSalesOrder](https://msdn.microsoft.com/en-us/library/mt607784.aspx)
Fulfills a sales order.
## [FullTextSearchKnowledgeArticle](https://msdn.microsoft.com/en-us/library/mt491160.aspx)
Performs a full-text search on knowledge articles in Dynamics 365 using the specified search text.
## [GenerateInvoiceFromOpportunity](https://msdn.microsoft.com/en-us/library/mt593066.aspx)
Generates an invoice from an opportunity. 
## [GenerateQuoteFromOpportunity](https://msdn.microsoft.com/en-us/library/mt607591.aspx)
Generates a quote from an opportunity. 
## [GenerateSalesOrderFromOpportunity](https://msdn.microsoft.com/en-us/library/mt607659.aspx)
Generates a sales order (order) from an opportunity. 
## [GenerateSocialProfile](https://msdn.microsoft.com/en-us/library/mt593014.aspx)
Returns an existing social profile record if one exists, otherwise generates a new one and returns it. 
## [GetInvoiceProductsFromOpportunity](https://msdn.microsoft.com/en-us/library/mt607526.aspx)
Retrieves the products from an opportunity and copy them to the invoice. 
## [GetQuoteProductsFromOpportunity](https://msdn.microsoft.com/en-us/library/mt607548.aspx)
Retrieves the products from an opportunity and copy them to the quote. 
## [GetSalesOrderProductsFromOpportunity](https://msdn.microsoft.com/en-us/library/mt607869.aspx)
Retrieves the products from an opportunity and copy them to the sales order. 
## [GetTrackingTokenEmail](https://msdn.microsoft.com/en-us/library/mt593007.aspx)
Returns a tracking token that can then be passed as a parameter to the SendEmailRequest message. 
## [ImportFieldTranslation](https://msdn.microsoft.com/en-us/library/mt608013.aspx)
Imports translations from a compressed file.
## [ImportMappingsImportMap](https://msdn.microsoft.com/en-us/library/mt607768.aspx)
Imports the XML representation of a data map and create an import map (data map) based on this data. 
## [ImportRecordsImport](https://msdn.microsoft.com/en-us/library/mt622418.aspx)
Submits an asynchronous job that uploads the transformed data into Microsoft Dynamics 365.
## [ImportSolution](https://msdn.microsoft.com/en-us/library/mt608117.aspx)
Imports a solution. 
## [ImportTranslation](https://msdn.microsoft.com/en-us/library/mt607744.aspx)
Imports translations from a compressed file. 
## [InsertOptionValue](https://msdn.microsoft.com/en-us/library/mt607647.aspx)
Inserts a new option value for a global or local option set. 
## [InsertStatusValue](https://msdn.microsoft.com/en-us/library/mt607839.aspx)
Inserts a new option into a StatusAttributeMetadata attribute. 
## [InstallSampleData](https://msdn.microsoft.com/en-us/library/mt608101.aspx)
Installs the sample data. 
## [InstantiateFilters](https://msdn.microsoft.com/en-us/library/mt607877.aspx)
Instantiates a set of filters for Dynamics 365 for Outlook for the specified user. 
## [InstantiateTemplate](https://msdn.microsoft.com/en-us/library/mt592993.aspx)
Creates an email message from a template (email template). 
## [LockInvoicePricing](https://msdn.microsoft.com/en-us/library/mt607781.aspx)
Locks the total price of products and services that are specified in the invoice. 
## [LockSalesOrderPricing](https://msdn.microsoft.com/en-us/library/mt607804.aspx)
Locks the total price of products and services that are specified in the sales order (order). 
## [LoseOpportunity](https://msdn.microsoft.com/en-us/library/mt607618.aspx)
Sets the state of an opportunity to Lost. 
## [Merge](https://msdn.microsoft.com/en-us/library/mt607669.aspx)
Merges the information from two entity records of the same type. 
## [OrderOption](https://msdn.microsoft.com/en-us/library/mt607483.aspx)
Sets the order for an option set. 
## [ParseImport](https://msdn.microsoft.com/en-us/library/mt622440.aspx)
Submits an asynchronous job that parses all import files that are associated with the specified import (data import). 
## [PickFromQueue](https://msdn.microsoft.com/en-us/library/mt593071.aspx)
Assigns a queue item to a user and optionally remove the queue item from the queue. 
## [ProcessInboundEmail](https://msdn.microsoft.com/en-us/library/mt607787.aspx)
Processes the email responses from a marketing campaign. 
## [PropagateByExpression](https://msdn.microsoft.com/en-us/library/mt491163.aspx)
Creates a quick campaign to distribute an activity to accounts, contacts, or leads that are selected by a query. 
## [ProvisionLanguage](https://msdn.microsoft.com/en-us/library/mt608077.aspx)
Provisions a new language. 
## [PublishAllXml](https://msdn.microsoft.com/en-us/library/mt607699.aspx)
Publishes all changes to solution components. 
## [PublishDuplicateRule](https://msdn.microsoft.com/en-us/library/mt622423.aspx)
Submits an asynchronous job to publish a duplicate rule. 
## [PublishProductHierarchy](https://msdn.microsoft.com/en-us/library/mt593011.aspx)
Publishes a product family record and all its child records. 
## [PublishTheme](https://msdn.microsoft.com/en-us/library/mt608018.aspx)
Publishes a theme and set it as the current theme. 
## [PublishXml](https://msdn.microsoft.com/en-us/library/mt593076.aspx)
Publishes specified solution components. 

###  Example
```JavaScript
var xml = "<importexportxml><entities><entity>account</entity></entities></importexportxml>";

var request = WebApiClient.Requests.PublishXmlRequest
    .with({
        payload: {
            ParameterXml: xml
        }
    });

WebApiClient.Execute(request)
    .then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [QualifyLead](https://msdn.microsoft.com/en-us/library/mt491164.aspx)
Qualifies a lead and create account, contact, and opportunity records that are linked to the originating lead record. 
## [QualifyMemberList](https://msdn.microsoft.com/en-us/library/mt607614.aspx)
Qualifies the specified list and either override the list members or remove them according to the specified option. 
## [QueryExpressionToFetchXml](https://msdn.microsoft.com/en-us/library/mt491165.aspx)
Converts a QueryExpression query to its equivalent FetchXML query
## [ReassignObjectsOwner](https://msdn.microsoft.com/en-us/library/mt607627.aspx)
Reassigns all records that are owned by the security principal (user or team) to another security principal (user or team). 
## [ReassignObjectsSystemUser](https://msdn.microsoft.com/en-us/library/mt607965.aspx)
Reassigns all records that are owned by a specified user to another security principal (user or team). 
## [Recalculate](https://msdn.microsoft.com/en-us/library/mt607675.aspx)
Recalculate system-computed values for rollup fields in the goal hierarchy. 
## [ReleaseToQueue](https://msdn.microsoft.com/en-us/library/mt593031.aspx)
Assigns a queue item back to the queue owner so others can pick it. 
## [RemoveFromQueue](https://msdn.microsoft.com/en-us/library/mt607534.aspx)
Removes a queue item from a queue. 
## [RemoveMembersTeam](https://msdn.microsoft.com/en-us/library/mt607537.aspx)
Removes members from a team.
## [RemoveParent](https://msdn.microsoft.com/en-us/library/mt607528.aspx)
Removes the parent for a system user (user) record. 
## [RemovePrivilegeRole](https://msdn.microsoft.com/en-us/library/mt593107.aspx)
Removes a privilege from an existing role. 
## [RemoveSolutionComponent](https://msdn.microsoft.com/en-us/library/mt608116.aspx)
Removes a component from an unmanaged solution. 
## [RemoveUserFromRecordTeam](https://msdn.microsoft.com/en-us/library/mt607735.aspx)
Removes a user from the auto created access team for the specified record. 
## [RenewContract](https://msdn.microsoft.com/en-us/library/mt593084.aspx)
Renews a contract and create the contract details for a new contract. 
## [RenewEntitlement](https://msdn.microsoft.com/en-us/library/mt607893.aspx)
Renews an entitlement. 
## [ReplacePrivilegesRole](https://msdn.microsoft.com/en-us/library/mt607752.aspx)
Replaces the privilege set of an existing role. 
## [Reschedule](https://msdn.microsoft.com/en-us/library/mt718082.aspx)
Reschedules an appointment, recurring appointment, or service appointment (service activity). 
## [ResetUserFilters](https://msdn.microsoft.com/en-us/library/mt607633.aspx)
Resets the offline data filters for the calling user to the default filters for the organization. 
## [RevertProduct](https://msdn.microsoft.com/en-us/library/mt608006.aspx)
Reverts changes done to properties of a product family, product, or bundle record, and set it back to its last published (active) state. 
## [ReviseQuote](https://msdn.microsoft.com/en-us/library/mt607543.aspx)
Sets the state of a quote to Draft. 
## [RevokeAccess](https://msdn.microsoft.com/en-us/library/mt607505.aspx)
Replaces the access rights on the target record for the specified security principal (user or team). 
## [RouteTo](https://msdn.microsoft.com/en-us/library/mt607729.aspx)
Routes a queue item to a queue, a user, or a team. 
## [SendBulkMail](https://msdn.microsoft.com/en-us/library/mt491166.aspx)
Sends bulk email messages.
## [SendEmail](https://msdn.microsoft.com/en-us/library/mt608061.aspx)
Sends an e-mail message. 

### Example
```JavaScript
// Execute from console when on a draft email form
var request = WebApiClient.Requests.SendEmailRequest
    .with({
        entityId: frames[0].Xrm.Page.data.entity.getId(),
        payload: {
            IssueSend: true
        }
    });

WebApiClient.Execute(request)
.then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [SendEmailFromTemplate](https://msdn.microsoft.com/en-us/library/mt607523.aspx)
Sends an e-mail message to a recipient using an e-mail template. 
## [SendFax](https://msdn.microsoft.com/en-us/library/mt607670.aspx)
Sends a fax. 
## [SendTemplate](https://msdn.microsoft.com/en-us/library/mt607717.aspx)
Sends a bulk email message that is created from a template. 
## [SetBusinessEquipment](https://msdn.microsoft.com/en-us/library/mt608087.aspx)
Assigns equipment (facility/equipment) to a specific business unit. 
## [SetBusinessSystemUser](https://msdn.microsoft.com/en-us/library/mt593023.aspx)
Moves a system user (user) to a different business unit. 
## [SetDataEncryptionKey](https://msdn.microsoft.com/en-us/library/mt608039.aspx)
Sets or restore the data encryption key. 
## [SetFeatureStatus](https://msdn.microsoft.com/en-us/library/mt491167.aspx)
TODO: SetFeatureStatus Action Description (Obviously no description yet)
## [SetLocLabels](https://msdn.microsoft.com/en-us/library/mt607609.aspx)
Sets localized labels for a limited set of entity attributes. 

###  Example
```JavaScript
var viewId = "31089fd8-596a-47be-9c9c-3ff82c7a8f8c";
var request = WebApiClient.Requests.SetLocLabelsRequest
    .with({
        payload: {
            Labels: [],
            EntityMoniker: {
                "@odata.type": "Microsoft.Dynamics.CRM.savedquery",
                savedqueryid: viewId
            },
            AttributeName: "name"
        }
    });

WebApiClient.Execute(request)
.then(function(response){
        // Process response
    })
    .catch(function(error) {
        // Handle error
    });
```
## [SetParentSystemUser](https://msdn.microsoft.com/en-us/library/mt607617.aspx)
Sets a new parent system user (user) for the specified user. 
## [SetProcess](https://msdn.microsoft.com/en-us/library/mt607705.aspx)
Sets the process that associates with a given target entity. The user can set to another business process or specify null to clear out the current process.
## [SetReportRelated](https://msdn.microsoft.com/en-us/library/mt607765.aspx)
Links an instance of a report entity to related entities. 
## [TransformImport](https://msdn.microsoft.com/en-us/library/mt608027.aspx)
Submits an asynchronous job that transforms the parsed data. 
## [TriggerServiceEndpointCheck](https://msdn.microsoft.com/en-us/library/mt622443.aspx)
Validates the configuration of a Microsoft Azure Service Bus solution’s service endpoint. 
## [UninstallSampleData](https://msdn.microsoft.com/en-us/library/mt608045.aspx)
Uninstalls the sample data.
## [UnlockInvoicePricing](https://msdn.microsoft.com/en-us/library/mt608015.aspx)
Unlocks pricing for an invoice. 
## [UnlockSalesOrderPricing](https://msdn.microsoft.com/en-us/library/mt608026.aspx)
Unlocks pricing for a sales order (order). 
## [UnpublishDuplicateRule](https://msdn.microsoft.com/en-us/library/mt593018.aspx)
Submits an asynchronous job to unpublish a duplicate rule. 
## [UpdateFeatureConfig](https://msdn.microsoft.com/en-us/library/mt491168.aspx)
TODO: UpdateFeatureConfig Action Description (Missing)
## [UpdateOptionValue](https://msdn.microsoft.com/en-us/library/mt607949.aspx)
Updates an option value in a global or local option set. 
## [UpdateProductProperties](https://msdn.microsoft.com/en-us/library/mt607561.aspx)
Updates values of the property instances (dynamic property instances) for a product added to an opportunity, quote, order, or invoice. 
## [UpdateSolutionComponent](https://msdn.microsoft.com/en-us/library/mt607611.aspx)
Updates a component in an unmanaged solution.
## [UpdateStateValue](https://msdn.microsoft.com/en-us/library/mt607556.aspx)
Updates an option set value in for a StateAttributeMetadata attribute. 
## [Validate](https://msdn.microsoft.com/en-us/library/mt607767.aspx)
Verifies that an appointment or service appointment (service activity) has valid available resources for the activity, duration, and site, as appropriate. 
## [ValidateSavedQuery](https://msdn.microsoft.com/en-us/library/mt607945.aspx)
Validates a saved query.
## [WinOpportunity](https://msdn.microsoft.com/en-us/library/mt607971.aspx)
Sets the state of an opportunity to Won. 
## [WinQuote](https://msdn.microsoft.com/en-us/library/mt607710.aspx)
Sets the state of a quote to Won. 
