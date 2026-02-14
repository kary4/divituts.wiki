markdown
# Creating a Web Form for Upcoming Events

In this article, we will build a public web form using [Plumsail Forms](https://plumsail.com) to collect data about future events. The form will capture event details, separate attendees into **Speakers** and **Visitors**, and save the selected country to group events later in reports.

Let’s get started!

## Table of Contents
1. [Accessing Plumsail Forms](#step-1-accessing-plumsail-forms)
2. [Designing the Form Layout](#step-2-designing-the-form-layout)
3. [Adding Custom Logic (JavaScript)](#step-3-adding-custom-logic-javascript)
4. [Connecting to Plumsail Documents](#step-4-connecting-to-plumsail-documents)
5. [Setting Up Delivery](#step-5-delivery)

---
_Note: The exact field titles are up to you. They don’t affect how the form works, so you can use any wording you like._

## Step 1: Accessing Plumsail Forms
1. Log in to your [Plumsail Account](https://account.plumsail.com).
2. Click **Forms** on the main navigation.
3. In the left sidebar, go to the **Forms** tab and click the **Create form** button.
4. You will be redirected to the **Form Designer**.

## Step 2: Designing the Form Layout
First, we will set up the main structure:
1. Drag a **Grid** container to the canvas.
2. Add a **Heading** control for the title (e.g., "Event Title").
3. Add a **Text** control for the subheading.

### Row 1: Event Title and Email
1. Add a new **Grid** below the header and split it into two columns (**6 + 6**).
2. Drag a **Text field** to the left column and set:
   * **Name**: `Email`
   * **Type**: `E-mail`
   * **Required**: Yes
3. Drag another **Text field** to the right column and and set:
   * **Name**: `EventTitle`
   * **Required**: Yes

### Row 2: Date, Country, and Flag
1. Add another **Grid** (6 + 6) below the first row.
2. Add a **Date field** to the left and set:
   * **Name**: `Date`
   * **Required**: Yes
   * **Start Date**: `Today + 3d`
3. In the right column, nest another **Grid** to split it further for the flag icon.
4. Place a **Dropdown field** on the left:
   * **Name**: `Country`
   * **Source**: `Excel`. This step may require extra permissions, depending on your data source, so you can select a local Excel file with the country list. You can download a sample list from https://datahub.io/core/country-list.
   * **Text Column**: `A`
   * **Value Column**: `B`
5. Place an **Image control** next to it:
   * **Name**: `CountryFlag`

2. Add a three-column **Data Table** for attendees.
   * Place the Data Table control in a new Grid row.
   * Click the plus icon on the Data Table module and create two more columns as follows:
     * **First Name**: (Required: Yes)
     * **Last Name**: (Required: No)
     * **Type**: Dropdown (Source: Static list - *Visitor*, *Speaker*)

### Row 3: Hidden Fields and Data Table
To include the country flag in the final PDF, we need a hidden field to store the URL:
1. Add a **Text field** before the Submit button:
   * **Name**: `CountryFlagUrl`
   * **Style**: `display: none !important;`.

## Step 3: Adding Custom Logic (JavaScript)
We need a script to display the flag automatically when a country is selected. Switch to the **JS** tab in the editor and paste the following at the very bottom:

```javascript
fd.rendered(() => {
    const country = fd.field('Country');
    const flag = fd.control('CountryFlag');      
    const flagUrl = fd.field('CountryFlagUrl');  

    const setFlag = (code) => {
        if (!code) {
            flagUrl.value = ''; 
            return;
        }
        const iso2 = String(code).toLowerCase();
        const url = `https://flagcdn.com{iso2}.png`;
        flag.source = url;              
        flagUrl.value = url;            
    };

    // Update flag when country changes
    country.$on('change', (value) => setFlag(value));
});
```
Click **Save** and use the Preview button to test the form.