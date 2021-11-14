## Login 

```azcli
$pat=$(az account get-access-token --query "{accessToken:accessToken}" -o tsv)
echo $pat | az devops login
```
