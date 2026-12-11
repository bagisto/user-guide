# Attribute Families

An attribute family is a set of attributes arranged in groups. Every product belongs to one family, chosen when you create the product, and the family decides which sections and fields its edit screen shows. Create a family for each kind of product that needs its own fields, such as **Clothing** with **Color**, **Size** and **Material**, or **Electronics** with **Brand** only.

## The families list

Go to **Catalog >> Attribute Families**. The **Families** list shows each family's **ID**, **Code** and **Name**.

<ImagePopup src="/images/attribute/family-grid.png" alt="Families list under Catalog >> Attribute Families" />

- **Search:** type in the search box to find families by code or name.
- **Filter:** click **Filter** to filter by **ID**, **Code** or **Name**.
- **Sort:** click **ID**, **Code** or **Name** in the header row.
- **Edit** (the pencil) opens the family, and **Delete** (the bin) deletes it. See [Delete a family](#delete-a-family).

## Create a family

1. Go to **Catalog >> Attribute Families**.
2. Click **Create Attribute Family**. The **Create Attribute Family** page opens with the groups and attributes of the **Default** family already in place.
3. In **General**, enter the **Code**. Start with a letter and use letters, numbers and underscores, such as `home_decor`. The code can't be changed later.
4. Enter the **Name**.

   <ImagePopup src="/images/attribute/create-family.png" alt="Create Attribute Family page with the Default family's groups and the Home Decor code and name" />

5. Arrange the groups and attributes. See [Groups and columns](#groups-and-columns).
6. Click **Save Attribute Family**.

The new family is offered in the **Family** list when you create a product.

## Groups and columns

The **Groups** panel has three columns:

- **Main Column**: the groups shown in the wide main column of the product edit screen.
- **Right Side Column**: the groups shown in the narrow column on the right.
- **Unassigned Attributes**: the attributes that aren't in this family. Type in its search box to find one by name.

Each group becomes a section of the product edit screen, titled with the group's name, and each attribute in the group becomes a field, in the order shown here. System groups and system attributes come with every store, and their icons carry a small mark. Each column and group shows how many groups or attributes it holds, and an empty group reads **Drag attributes here**.

### Arrange groups and attributes

- **Reorder a group:** drag it by its handle. Drop it in the other column to move it there.
- **Move an attribute:** drag it by its handle to another place in its group, or into another group.
- **Add an attribute:** drag it from **Unassigned Attributes** into a group.
- **Collapse a group:** click the arrow next to its name.

Your changes are kept only when you click **Save Attribute Family**.

### Add a group

1. Click **Add Group**. The **Add New Group** dialog opens.
2. Enter the **Code**. It must be different from the codes of the family's other groups.
3. Enter the **Name**, the title of the section on the product edit screen. It must be different from the names of the family's other groups.
4. Choose the **Column**: **Main Column** or **Right Side Column**.
5. Under **Name in Each Locale**, enter the group's name in each language you want it translated into. Leave a locale empty to use the **Name**.

   <ImagePopup src="/images/attribute/family-add-group.png" alt="Add New Group dialog for a Care Instructions group in the Main Column, with its name in each locale" />

6. Click **Add Group**. The group is added at the bottom of the column.
7. Drag attributes into the group.
8. Click **Save Attribute Family**.

### Rename a group

1. Click the pencil next to the group's name, or click the name of a selected group again. The name turns into a text box.
2. Type the new name.
3. Press **Enter**.
4. Click **Save Attribute Family**.

This changes the **Name**. If the group also has a name for the language the admin panel is shown in, the product edit screen keeps showing that one, so change it too. See [Name a group in each locale](#name-a-group-in-each-locale).

### Name a group in each locale

From Bagisto 2.5.2, the product edit screen titles each section with the group's name in the language the admin panel is shown in, and uses the **Name** for a language left empty. When a store upgrades from an earlier release, each existing group's name is copied into every locale.

1. Click the group's name to select it.
2. Click **Edit Group**. The **Edit Group** dialog opens with the group's **Name** and **Name in Each Locale**.
3. Under **Name in Each Locale**, enter the group's name for each language.

   <ImagePopup src="/images/attribute/family-edit-group.png" alt="Edit Group dialog for the General group with its name in each locale" />

4. Click **Save Group**.
5. Click **Save Attribute Family**.

### Remove an attribute

1. Drag the attribute from its group into **Unassigned Attributes**.
2. Click **Save Attribute Family**.

System attributes, such as **SKU**, **Name** and **Price**, can't be removed from a family. If you drag one into **Unassigned Attributes**, it moves back and **You can not remove system attributes from attribute family.** appears. You can still move them to another group.

Products in the family keep the values they had for a removed attribute, but the field no longer appears on their edit screen or their product page. If you add the attribute back, the field returns with its values.

### Delete a group

1. Click the group's name to select it.
2. Click **Delete Group**.
3. Confirm the deletion.
4. Click **Save Attribute Family**.

A group that holds system attributes can't be deleted, and **This group contains system attributes. First move system attributes to another group and try again.** appears. Move the system attributes to another group first. The other attributes of a deleted group go back to **Unassigned Attributes**.

::: tip Keep the Price, Inventories and Meta Description groups
On the product edit screen, the **Price** group of the **Default** family also holds the customer group prices, **Inventories** holds the stock quantity of each inventory source, and **Meta Description** shows the search result preview. A family without these groups doesn't show those blocks.
:::

## Edit a family

1. Go to **Catalog >> Attribute Families**.
2. Click **Edit** on the family's row. The **Edit Attribute Family** page opens.
3. Change the **Name**, the groups or the attributes. The **Code** can't be changed.
4. Click **Save Attribute Family**.

<ImagePopup src="/images/attribute/attribute-family.png" alt="Edit Attribute Family page for the Clothing family with its groups and unassigned attributes" />

The changes apply to every product in the family.

## Delete a family

1. Go to **Catalog >> Attribute Families**.
2. Click **Delete** on the family's row.
3. Confirm the deletion.

A family can't be deleted when:

- it's the **Default** family. **The default attribute family can not be deleted.** appears.
- products use it. A message says the family is used in products. A product's family can't be changed, so delete those products first or keep the family.

## How the family shapes the product edit screen

The family's groups become the sections of the product edit screen, in their column and position:

- The **Main Column** groups fill the wide column, followed by the images, the videos, the product type's section and the related products.
- The **Right Side Column** groups fill the narrow column, followed by the channels and the categories.
- A group with no attributes isn't shown.

If all of a family's groups are in one column, the images, videos, product type section, related products, channels and categories move to a narrow column on the right.

The **Default** family has **General**, **Description** and **Meta Description** in the main column, and **Price**, **Shipping**, **Settings**, **Inventories** and **RMA** in the right side column. The product type then hides the sections it doesn't use. See [How the family and the type decide the fields](../product-types/products.md#how-the-family-and-the-type-decide-the-fields).
