Azure Data Factory allows you to bring the rich organizational data in your Office 365 tenant into Azure in a scalable way and build analytics applications and extract insights based on these valuable data assets. Visit the Azure Data Factory documentation on the [Office 365 Connector](https://docs.microsoft.com/en-us/azure/data-factory/connector-office-365) for more information on the connector. 

## Trigger Activation

As seen in the blow samples, the created ARM template only deploys the resource for the trigger definition. In order, to invoke the trigger on app installation you will need to add the following to the ARM template for the same named trigger. 

> * Unless you have a preset time as your trigger start time, a parameter in the **createUiDefinition.json** can be used to pass in a desired start time to run your pipeline

```
    {
      "type": "Microsoft.DataFactory/factories/triggers/status",
      "name": "[concat(variables('dataFactoryName'), '/', variables('triggerName'), '/start')]",
      "apiVersion": "2017-09-01-preview",
      "dependsOn": [
        "[concat('Microsoft.DataFactory/factories/', variables('dataFactoryName'), '/triggers/', variables('triggerName'))]"
      ],
      "properties": {}
    },
```

## Copy Rate

Microsoft Graph data connect is a bulk data copy functionality, and it is optimized for large amounts of data. For large numbers of users and many records, data connect may be hundreds to thousands of times faster than calling the Microsoft Graph REST API. The design goal for Microsoft Graph data connect is to copy 12 months of communications history for any number of users within 24 hours. On the other hand, if you are copying small amounts of data, expect the pipeline to run for at least 30 minutes.

## Samples

Listed below are samples that should enable you to bootstrap into successfully copying data from Office 365.

1. [Create a pipeline via the ADF UX](https://docs.microsoft.com/en-us/azure/data-factory/load-office-365-data)

2. [Create a pipeline with ARM template and deploy with Powershell](https://github.com/OfficeDev/MS-Graph-Data-Connect/tree/master/ARMTemplates) : The following include samples to do the following and more! 
   * Hello World Sample
   * Incremental sync using
       * SQL watermark table
       * Tumbling Window Trigger 
   * Samples for different support sinks
       * Azure Blob
       * ADLS Gen 1
       * ADLS Gen 2

If you have requests for other samples or would like to contribute, please reach out to us [here](https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Contact-Us)
      
