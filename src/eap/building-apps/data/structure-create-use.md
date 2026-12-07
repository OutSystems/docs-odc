---
summary: ODC structures and records help you create compound data types, map aggregate results, and reuse grouped data in REST API actions.
locale: en-us
guid: 0453b145-9d9c-4b7c-bf8f-f3a62af56a4f
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/file/6G4tyYswfWPn5uJPDlBpvp/Building-apps?type=design&node-id=5024%3A1029&mode=design&t=EwnGtDJiGAm6txO0-1
tags:
  - Data
  - Data Model
  - REST
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
  - mentor studio
coverage-type:
  - apply
  - evaluate
topic:
  - compound-data-types
isautopublish: true
---

# Use structures and records to create compound data types

During app development, consider using a variable to hold a collection of variables with various data types, grouped for logic efficiency. This approach is useful, for instance, when you assign values returned by an action without needing separate outputs for each value.

In OutSystems, you can create structured values using structures or records. A structure is a reusable custom data type defined within your module, while a record is specific to a single variable that you can't use elsewhere.

In ODC, to declare and use a structure:

1. On the Data tab, right-click the folder structures and select **Add Structure** to add a new structure.
1. To add an attribute, right-click the new structure, select **Add Structure Attribute**, and change the properties of the attribute such as the name and the data type.
1. Create a new variable.
1. Set the variable's data type to the structure you've created.

In the cross-platform ODC Studio, to create a record for a variable, you need to:

1. Create a new variable in the element where you want to use the record.
1. Select the variable and change its **Data Type** to **Record...**.

    A Text attribute is added to the variable.

   ![Screenshot showing how to change the data type of a variable to 'Record' in OutSystems ODC Studio.](images/change-data-type-odcs.png "Changing Data Type in ODC Studio")

1. (Optional) change the **Data Type** and the **Name** of the attribute.
1. In the variable context menu you can add more attributes to the record.

    ![Screenshot demonstrating the process of adding an attribute to a record in OutSystems ODC Studio.](images/add-attribute-odcs.png "Adding an Attribute to a Record in ODC Studio")

In the cross-platform ODC Studio, to create a record for a variable, you need to:

1. Create a new variable in the element where you want to use the record.
1. Select the variable and change its **Data Type** to **Record...**.
1. In the pop-up window, add attributes to the record and define the data types of the attributes.

## Example using a record

For an app focused on discovering and evaluating places of interest, used for mapping and navigating, you can utilize a REST API method to retrieve fundamental details about each place. This includes the place's Id, name, and average rating, which are stored in the Place and Review entities.

Since the data type that you assign to the output parameter is used here, you can use a record:

1. Expose a REST API, name it Place and create the method GetPlace.
1. Add an input parameter to the GetPlace method named  `PlaceId`. Ensure the **Data Type** is **Place Identifier**.

    ![Screenshot highlighting the PlaceId input parameter in the Place REST API configuration in OutSystems.](images/place-rest-api-input-param-odcs.png "Place REST API Input Parameter Configuration")

1. To define the logic of the GetPlace method, in the element tree, double-click **GetPlace**.
1. Drag an aggregate from the toolbox into the action flow.
1. Add the Place and Review entities to the aggregate.
1. Filter the aggregate ensuring the Place.Id attribute matches the PlaceId parameter.
1. Add a filter condition with `Place.Id = PlaceId`.

   ![Screenshot of the aggregate filter condition Place.Id = PlaceId configured in OutSystems ODC Studio.](<images/filter-aggregate-odcs.png> "Aggregate Filter Condition in ODC Studio")

1. In the GetPlace method, add an output parameter called `PlaceInformation`.
1. Set the PlaceInformation **Data Type** to **Record...**. A Text attribute is added to the variable.
1. Change the **Data Type** of the Text attribute to the **Place** entity and its **Name** to `Place`.
1. Add a new attribute from the **PlaceInformation** context menu.
1. Change the **Data Type** of the attribute to the **Review** entity and its **Name** to `Review`.

    ![Interface display showing the configuration of the 'PlaceInformation' output parameter as a record with Place and Review attributes in OutSystems.](images/out-param-record-odcs.png "Output Parameter Record Configuration in OutSystems")

    <div class="info" markdown="1">

    You can also use the suggested Data Type **GetPlaceById Record Type** to set the PlaceInformation data type as a compound data as covered by steps 6 to 9.

    </div>

1. In the GetPlace method flow, assign the result of the aggregate to the output parameter.
    1. From the toolbox, drag an assign after the aggregate.
    1. Add an assignment by setting the **Variable** to `PlaceInformation` and the **Value** to `GetPlaceById.List.Current`.

   ![Screenshot of the logic flow in ODC Studio where the result of an aggregate is assigned to the 'PlaceInformation' output parameter.](images/assign-values-output-param-odcs.png "Assigning Values to Output Parameter in ODC Studio")

## Example using a structure

In an app for discovering and reviewing places of interest, you can create a REST API method to provide basic details about a registered end user. This includes their Id, name, and profile picture.

To reuse user information in another action, create a structure to hold this data, enabling data type reuse.

1. On the Data tab, right-click the folder structures and add a new structure named `UserInfo`.

1. Add the following attributes to the new structure:

    * `Id` of type User Identifier
    * `Name` of type Text
    * `Photo` of type Binary Data

      ![Screenshot of the UserInfo structure with attributes Id, Name, and Photo in OutSystems.](images/example-structure-odcs.png "Example Structure in OutSystems")

1. Expose a REST API named User and create the method GetUser.

1. Add an input parameter with the User Id for which to return information.

1. In the action flow, add an aggregate with the User and Profile entities and filter using the User Id input parameter.

1. Add an output parameter called UserInformation and assign the UserInfo structure as its the data type.

1. To assign the values to the output variable, add an Assign element to the action and assign the first element returned from the aggregate.

1. Since the data type returned by the aggregate is different from the output variable, map the attributes from the aggregate output to the output parameter attributes.

## Correct compound data type output

The platform guarantees that the data type is valid, and you decide whether it's the right data type for your logic. The following checks are examples, not a complete list.

* **Structure or record.** A structure is a reusable data type that several variables or actions share. A record belongs to a single variable.
* **Attribute data types.** Each attribute of the structure or record has the data type of the value it receives, such as a `User Identifier` for a user Id or `Binary Data` for a photo.
* **Mapping.** When the data type that an aggregate returns differs from the output variable, each attribute of the aggregate output is mapped to an attribute of the output parameter.
* **Output parameter.** The output parameter of a REST API method or action uses the intended structure or record as its data type, and the assignment sets its attributes.

## Related resources

The following resource describes what the platform guarantees and what you check in a Mentor Studio proposal.

* For what the platform guarantees and what you validate, refer to [Platform guarantees and AI interpretation](../../agentic-development/odc-ai-and-platform.md).
