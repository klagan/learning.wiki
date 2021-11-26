# What is an APIM?

API management service (APIM) enables the management and access to APIs. It controls the flow of traffic and the orchestration of backend calls. It can manage quota limits and throttle calls where required which helps tune your service across consumers.

## Auth server vs Identity server

[Link 1](https://docs.microsoft.com/azure/architecture/reference-architectures/apis/protect-apis)  
[Link 2](https://docs.microsoft.com/azure/api-management/api-management-howto-protect-backend-with-aad)  
[Link 3](https://techcommunity.microsoft.com/t5/azure-paas-blog/protect-api-s-using-oauth-2-0-in-apim/ba-p/2309538?lightbox-message-images-2309538=276648iEC41904766E90828)

### OAuth2

- Utilises authorisation server
- for token acquisition by the developer console when running API calls

### Identity

- Utilises authentication and authorisation server
- for user login of the developer console

[Link 1](https://docs.microsoft.com/azure/api-management/api-management-howto-log-event-hubs)  
[Link 2](https://docs.microsoft.com/rest/api/apimanagement/2019-12-01/logger/create-or-update)  
[Link 3](https://www.svenmalvik.com/azure-apim-with-eventhub/)

## Event hub integration

[Link 1](https://docs.microsoft.com/azure/event-hubs/event-hubs-diagnostic-logs)  
[Link 2](https://azure.microsoft.com/updates/azure-api-management-and-azure-event-hubs-integration/)  
[Link 3](https://azure.microsoft.com/resources/videos/integrate-azure-api-management-with-event-hubs/)  

## Sample policy

```xml
<policies>
    <inbound>
        <base />
        <cors>
            <allowed-origins>
                <origin>*</origin>
            </allowed-origins>
            <allowed-methods>
                <method>*</method>
            </allowed-methods>
            <allowed-headers>
                <header>*</header>
            </allowed-headers>
            <expose-headers>
                <header>*</header>
            </expose-headers>
        </cors>
        <validate-jwt header-name="Authorization" failed-validation-httpcode="401" failed-validation-error-message="Unauthorized API Call" require-expiration-time="true" require-signed-tokens="true">
            <openid-config url="https://login.microsoftonline.com/aaaaaaaa-bbbb-bbbb-bbbb-cccccccccccc/v2.0/.well-known/openid-configuration" />
            <audiences>
                <audience>aaaaaaaa-bbbb-bbbb-bbbb-cccccccccccc</audience>
            </audiences>
            <issuers>
                <issuer>https://login.microsoftonline.com/aaaaaaaa-bbbb-bbbb-bbbb-cccccccccccc/v2.0</issuer>
            </issuers>
        </validate-jwt>
        <set-backend-service backend-id="coreapi-backend" />
    </inbound>
    <backend>
        <forward-request />
    </backend>
    <outbound />
    <on-error />
</policies>
```

## Scopes vs Roles

• a user grants consent of permissions to access client resources to an application
• an application designates a user against a role
• an application asks consent of permissions to access user data
• an application sets a user role

[Link 1](https://docs.microsoft.com/azure/active-directory/develop/scenario-protected-web-api-verification-scope-app-roles)

```csharp
[Authorize]
public class TodoListController : Controller
{
    /// <summary>
    /// The web API will accept only tokens 1) for users, 2) that have the `access_as_user` scope for
    /// this API.
    /// </summary>
    static readonly string[] scopeRequiredByApi = new string[] { "access_as_user" };

    // GET: api/values
    [HttpGet]
    public IEnumerable<TodoItem> Get()
    {
        HttpContext.VerifyUserHasAnyAcceptedScope(scopeRequiredByApi);
        // Do the work and return the result.
        // ...
    }
    ...
}
```

## Soft delete/purging apim

```bash
# retrieve an azcli token
TOKEN=$(az account get-access-token --query accessToken --output tsv)

# list the deleted apim services
az rest --method GET --url 'https://management.azure.com/subscriptions/{subscriptionId}/providers/Microsoft.ApiManagement/locations/{location}/deletedservices/{name of service}?api-version=2020-06-01-preview'

# purge the deleted service
az rest --method DELETE --url 'https://management.azure.com/subscriptions/{subscriptionId}/providers/Microsoft.ApiManagement/locations/{location}/deletedservices/{serviceName}?api-version=2020-06-01-preview'

# purge ALL the deleted services
az rest --method DELETE --url 'https://management.azure.com/subscriptions/{subscriptionId}/providers/Microsoft.ApiManagement/locations/{location}/deletedservices?api-version=2020-06-01-preview'
```
