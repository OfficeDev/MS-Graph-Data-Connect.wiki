## Running an ADF Pipeline

Execute the following commands in your shell to kick off the ADF pipeline.

1. Create variable for resource group name, data factory name, and pipeline name

    ```Powershell
    $resourceGroupName = <name of the managed resource group which contains the data factory>
    $dataFactoryName = <data factory name>
    $pipelineName = <pipeline name that was specified in the ARM template under variables section>
    ```
1. Start the pipeline:

    ```powershell
    Invoke-AzureRmDataFactoryV2Pipeline -ResourceGroupName $resourceGroupName -DataFactory $dataFactoryName -PipelineName $pipelineName
    ```


## Schedule a pipeline

Execute the following commands in your shell to run the pipeline on a scheduled basis.

##### Powershell

1. Create variable for resource group name, data factory name, and trigger name

    ```Powershell
    $resourceGroupName = <managed resource group name>
    $dataFactoryName = <data factory name>
    $triggerName = <trigger name>
    ```
1. Start trigger:

    ```Powershell
    Start-AzureRmDataFactoryV2Trigger -ResourceGroupName $resourceGroupName -DataFactoryName $dataFactoryName -TriggerName $triggerName
    ```
1. Get status of the trigger:

    ```Powershell
    Get-AzureRmDataFactoryV2Trigger -ResourceGroupName $resourceGroupName -DataFactoryName $dataFactoryName -Name $triggerName
    ```

You should see a response similar to the following.

```
TriggerName : ManagedAccesMSGraphTrigger
ResourceGroupName : ManagedAccessMSGraph\_ResourceGroup
DataFactoryName : ManagedAccessMSGraph2DataFactory
Properties :
    Microsoft.Azure.Management.DataFactory.Models.ScheduleTrigger
RuntimeState : Started
```

If you need to stop the trigger, use the following command.

```Powershell
Stop-AzureRmDataFactoryV2Trigger -ResourceGroupName $resourceGroupName -DataFactoryName $dataFactoryName -TriggerName $triggerName
```

## Monitor a Pipeline

1. In the [Azure Portal](https://portal.azure.com), go to your data factory.

2. Click on the **Author & Monitor** quick link tile.

3. In the Azure Data Factory page that opens, click on the monitor icon. You will be able to see the ADF pipelines and their status.

> **NOTE:** You can find more info on these commands [here](https://docs.microsoft.com/en-us/powershell/module/azurerm.datafactoryv2/?view=azurermps-5.7.0)