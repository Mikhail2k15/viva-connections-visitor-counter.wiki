Welcome to the viva-connections-visitor-counter wiki!

Application Insights Kusto query
`customEvents`
`| extend`
    `jobTitle = tostring(customDimensions['jobTitle']),`
    `officeLocation = tostring(customDimensions['officeLocation']),`
    `client_CountryOrRegion,`
    `client_Browser,`
    `client_OS `