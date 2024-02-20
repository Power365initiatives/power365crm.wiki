## Access to the specific Model Driven App

After installing the Core solution and the Sales solution, go to your list of apps and enter into the Sales Center Model Driven App:

![image](https://github.com/Power365initiatives/power365crm/assets/117593801/9e5d3fff-3d02-4f31-b459-1a8bd62ea1a5)

## Creating a Prospect
Go to Prospect table then click new button:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/5613a9fe-56b8-4ab2-baf9-6dabb13844e4)

Fill in the required and recommended columns:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/a251f6e6-a5f9-4432-96f4-aac0ffc0ea12)

Then click in Save.

## Qualify a Prospect
After the Prospect is created, you can click in ribbon button called Qualify:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/0e964a88-53f8-4ec7-88bb-ea4f5fd48f1a)

Then a Custom Page will be opened:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/12068e81-fd3f-4ec8-8361-a7545150f8c6)

You can then choose which records you want to create - just an Account, just a Contact, just an Opportunity, or perhaps all of these records (which is recommended).
If you choose to create all of these records, they will be related to each other, so you click in Qualify button:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/6edbcfdb-f313-435f-a20f-31fd4e4d10f4)

And after a few seconds you will be redirected to the created Opportunity and you will see that the created account and the created contact are also related to that opportunity. Please note that also the BPF moved to the next phase (Develop):
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/a6f0cd66-36ef-4ade-bc06-add51b66938c)

## Create a Quote
When you try to develop the opportunity sales process you will need to create a Quote to send it to your customer, in that case you can click in Add Quote button:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/5aa83be8-5e41-4805-bb3e-ea542fefd1f4)

A pop-up message will appear asking if you are sure to create a quote, click Ok:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/7c8fc8f4-eccf-45bb-aa78-12a875f5e80b)

A custom logic will then be called and, in the background the quote and its products will be created automatically:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/2a2b4313-1b9b-4f68-b922-de2371e15d53)

## Close an Opportunity
If you decide to close the opportunity as Won or Lost, click one of the two buttons on the ribbon:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/c79d4cee-8bfc-4a44-b3a0-14f8e9cfca24)

Either you click in Won or Lost button, a Custom Page will be opened:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/f5e94d0c-3ddc-48a3-8229-db2c7ddee821)

Then you can enter some additional information about the closure of the opportunity like the Actual revenue or the close date.
Same happens if you click Lost button, the only difference if an additional field (Status reason) that you will have to set:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/bfebfd15-a7fc-42ca-8c15-140a690cdabd)

## Field Mapping Management (Quote and Quote products creation)
If you want to manage which columns should be set in the Quote when it is automatically created from the Opportunity, go to Advanced Settings, open the Power365CRMSales Solution and then go to the Opportunity table, go to the 1:N relationships and then open to the Quote relationship:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/87f14ce2-0542-4ff2-8b9d-f1f04e8372fd)

Then go to Mappings and there you can create a new field mapping between Opportunity and Quote or delete a field mapping if it is no longer necessary to establish the corresponding column in the Quote:
![image](https://github.com/Power365initiatives/power365crm/assets/117593801/e4f406c7-e5d1-4579-b72b-29a74addf45d)




