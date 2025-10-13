# 📄 DocMaker

The DocMaker module helps you automatically generate richly formatted `.docx` documents by merging structured data from XML files into predefined templates. This tool is ideal for legal professionals, advisors, and administrative agencies looking to save time and avoid manual errors.

[![How To Use DocMaker in DocToys](https://github.com/rabazco/DocToys/blob/main/doc/images/overview/doctoys_msstore_document_assembler_en.png)](https://www.youtube.com/watch?v=iXC3BG4pZYs)

Click on the image to watch the DocMaker tutorial on YouTube.

## ✨ Key Features

-   Merge XML data into `.docx` templates with precision.
    
-   Use **content controls** to bind template fields to XML values.
    
-   Supports **Microsoft Word** and **LibreOffice Writer** workflows.
    
-   Customize templates once and reuse them indefinitely.
    
-   Full support for nested, repeating, and conditional content.
    

## 📁 Workflow Overview

1.  **Prepare your XML file** — This file contains the data (e.g. tax form exports, client information).
    
2.  **Design your DOCX template** — Use content controls to insert dynamic fields.
    
3.  **Bind content controls to XPath** — Each control references a value in the XML file.
    
4.  **Run the assembler** — The tool reads your XML and generates a filled-in document.

## 📝 Creating Templates

### ➕ Insert Content Controls

Content controls are placeholders in your `.docx` template that will be filled with data from your `.xml` source file.
| Platform |  Action|
|--|--|
| **Microsoft Word** | Enable the **Developer Tab**, and use **Rich Text Content Controls** |
| **LibreOffice Writer** | Use **Content Controls** from the toolbar or via shortcut |


💡 **Tip**: Assign keyboard shortcuts to insert controls faster. You can also select any text and convert it into a content control.

### 🏷️ XML data source sample file:

    ﻿<?xml version="1.0" encoding="utf-8"?>
    <Customer>
      <CustomerID>1</CustomerID>
      <Name>John Smith</Name>
      <HighValueCustomer>True</HighValueCustomer>
      <Orders>
        <Order Number="1">
          <ProductDescription>My Awesome Product</ProductDescription>
          <Quantity>10</Quantity>
          <OrderDate>December 20, 2025</OrderDate>
        </Order>
        <Order Number="2">
          <ProductDescription>My Wonderful Product</ProductDescription>
          <Quantity>3</Quantity>
          <OrderDate>December 26, 2025</OrderDate>
        </Order>
      </Orders>
    </Customer>


### 📝 DOCX template sample file:

Dear `<Content Select="./Name" />`,

On the Insert tab, the galleries include items that are designed to coordinate with the overall look of your document.

_Important note: Your new customer ID: `<Content Select="./CustomerID" />`._

When you create pictures, charts, or diagrams, they also coordinate with your current document look.

    <Table Select="./Orders/Order" />
| **Description** | **Quantity** | **Order Date** |
|--|--|--|
| `./ProductDescription` | `./Quantity` | `./OrderDate` |

    <Repeat Select="./Orders/Order"/>

The description for Order #`<Content Select="@Number"/>` is `<Content Select="./ProductDescription"/>`.

Quantity: `<Content Select="./Quantity"/>`

Date: `<Content Select="./OrderDate"/>`

    <EndRepeat/>

✨

    <Conditional Select="./HighValueCustomer" Match="True"/>

Because you are one of our largest customers, we are inviting you to an open house next Tuesday in our main office.

This content can include **Select**, **Table**, or nested **Conditional** content.

_Don’t forget: Your new customer ID is `<Content Select="./CustomerID"/>`_

    <EndConditional/>

We really appreciate your business.

----------
<br>
<br>

## 🧩 Template Command Reference for the DocMaker

The DocMaker uses XML-based commands embedded in rich text content controls to dynamically generate document content. Below are the recognized commands and how to use them.

----------

## 📌 1. `<Content Select="..." />`

### Inserts a single value from the XML into the document.


    
    <Content  Select="./Name" />

-   **Purpose**: Inserts the selected value inline at the location of the content control.
    
-   **Example Output**:  
    If the XML contains `<Name>John Doe</Name>`, the tag will be replaced with “John Doe”.
    
-   **Usage**: Ideal for names, IDs, amounts, or other scalar values.
    

----------

## 📌 2. `<Table Select="..." />`

### Generates dynamic table rows based on a repeating set of XML nodes.

    <Table  Select="./Orders/Order" />

-   **Purpose**: Clones the row containing the tag for each matched node.
    
-   **Requirement**: The table row must already be formatted in the document with placeholders for values.
    
-   **Usage**: Best for inserting lists of items, invoices, transactions, etc.
    

----------

## 📌 3. `<Repeat Select="..."> ... <EndRepeat />`

### Repeats a block of content for each matching XML node.

    <Repeat  Select="./Orders/Order">
      The description for Order #<Content  Select="@Number"/> is <Content  Select="./ProductDescription"/>. 
    <EndRepeat/>

 

-   **Purpose**: Loops over the specified XPath and inserts the inner content each time.
    
-   **Supports**: Inline elements like `<Content />` within the repeated block.
    
-   **Usage**: Suitable for structured but non-tabular repeated information.
    

----------

## 📌 4. `<Conditional Select="..." Match="..."> ... <EndConditional />`

### Conditionally shows content based on an XPath expression's value.

    <Conditional  Select="./HighValueCustomer"  Match="True">
      Because you are one of our largest customers, we are inviting you... 
    <EndConditional/>

-   **Purpose**: Includes the block of content only if the selected value matches.
    
-   **Example**: Useful for VIP messages, legal clauses, or variable instructions.
    

----------

## 🔧 Optional Attributes

| Attribute | Used In | Description |
|--|--|--|
| `Select` | All | XPath expression selecting the XML node(s) to operate on
| `Match` | `Conditional` | Value that the XPath result must match for the content to be included

----------

## 📝 Notes

-   All commands must be placed inside **rich text content controls**.
    
-   XPath must follow **XPath 1.0** syntax.
    
-   Supported in both **Microsoft Word** (with Developer Tab) and **LibreOffice Writer**.
    
-   You can assign a **keyboard shortcut** in both applications to quickly insert or convert content into a content control.
    

----------

## 🖥️ Application Workflow

1.  Select  the `.xml` source file and the `.docx` template.
    
2.  Click **Run** button.
    
3.  The output file is generated with the data inserted automatically.
    

----------

## 📷 Visual Guides

### 🎞️ Enabling Developer Tab in Microsoft Word
Options > Customize Ribbon > **Add** Developer
▶️ _[Insert animation showing how to enable the Developer tab]_

### 🎞️ Inserting a Content Control
**LibreOffice**
Form > Content Control > **Rich Text**
▶️ _[Insert animation: LibreOffice – inserting content control]_

**Microsoft Word**
Developer tab> Content Control > **Rich Text**
▶️ _[Insert animation: Microsoft Word – inserting content control]_  

## ⌨️ Shortcuts
Assign keyboard shortcuts to insert controls faster.

**LibreOffice**

 - Goto **Tools > Customize > Keyboard**.
 - Select a **Shortcut** from the list (e.g: <kbd>Alt</kbd>+<kbd>F1</kbd>).
 - In the **Functions** section at the bottom of the dialog, write ***Rich text content control***.
 - Click **Assign**  button.
 - Click **Accept**  button.

**Microsoft Office**

 - Goto Options > Customize Ribbon > Keyboard shortcuts at the bottom > Customize.
 - Select **Developer Tab** from the **Categories** list.
 - Select **ContentControlRichText** from the **Commands** list.
 - Select the **Press new shortcut key** textbox.
 - Press your desired shorcut key combo (e.g: <kbd>Alt</kbd>+<kbd>F1</kbd>).
 - Click **Assign** button.

Now you can create a content control or select any text to convert it into a content control by hitting the assigned shortcut.

----------

## ✅ Supported Use Cases

-   Inheritance declarations
    
-   Contract pre-filling
    
-   Tax-related document generation
    
-   Legal drafts from existing form data
    
-   HR reports from structured employee records
    

----------

## 🔒 Why Use This Module?

-   **Accuracy**: Avoid redundant manual typing and copy-paste errors.
    
-   **Efficiency**: Save hours of formatting and editing.
    
-   **Flexibility**: Works with most `.docx` editors supporting content controls.
    
-   **Cost-saving**: Automate routine documents at a fraction of the cost.