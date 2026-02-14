# Creating a Web Form for Upcoming Events

In this article, we will build a public web form using [Plumsail Forms](https://plumsail.com) to collect data about future events. The form will capture event details, separate attendees into **Speakers** and **Visitors**, and save the selected country to group events later in reports.

Let’s get started!

## Table of Contents
1. [Accessing Plumsail Forms](#step-1-accessing-plumsail-forms)
2. [Designing the Form Layout](#step-2-designing-the-form-layout)
3. [Adding Custom Logic (JavaScript)](#step-3-adding-custom-logic-javascript)
4. [Connecting to Plumsail Documents](#step-4-connecting-to-plumsail-documents)
5. [Setting Up Delivery]([Setting Up Delivery](#step-5-setting-up-email-delivery))

---
_Note: The exact field titles are up to you. They don’t affect how the form works, so you can use any wording you like._

## Step 1: Accessing Plumsail Forms
1. Log in to your [Plumsail Account](https://account.plumsail.com).
2. Click **Forms** on the main navigation.
3. In the left sidebar, go to the **Forms** tab and click the **Create form** button.
4. You will be redirected to the **Form Designer**.
<br>
<br>

| ![gif](https://github.com/user-attachments/assets/8d73703a-cbdc-4de9-849a-0f7566be659f) |
|:--:|
| *Accessing Plumsail forms* |
<br>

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

<br>

Here is a short GIF that illustrates the process and gives you a quick overview:

<br>

| ![gif](https://github.com/user-attachments/assets/e4c20672-f5fb-42db-83d2-7cc8805ec380) |
|:--:|
| *Form Designer overview: drag, drop, and configure elements.* |

<br>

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
Save the changes by clicking the **Save** button at the top left, and click the **preview** link to see what the form looks like on the Frontend.
The form is now ready to be submitted!

<br>

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/bfc13fdd-b53f-4b6e-8008-72ecee8f239e" />

<br>

## Step 4: Connecting to Plumsail Documents

Now that your form is ready, the next step is to automatically generate a PDF report whenever someone submits the form. We will use **Plumsail Documents** to achieve this.

### Create a New Process
1. Go to your [Plumsail Main Page](https://account.plumsail.com/) and click the **Documents** button.
2. Click the **Add process** button.
3. Select **Start from shared template** (or Premade template).
4. Choose the **Basic invoice** template (this is a good starting point).
5. Enter a name for your process and click the **Create** button.

### Understanding Tokens
In Plumsail, **Tokens** are placeholders that represent your form fields. They are enclosed in double curly braces, like this: `{{Email}}`. 
When the form is submitted, the system replaces the token with the actual data entered by the user.

### Basic Tokens
For our form, you can use these basic tokens in your document:
* `{{EventTitle}}` — Name of the event.
* `{{Email}}` — Email address.
* `{{Country}}` — Selected country code.
* `{{Date}}` — Event date.
* `{{#picture CountryFlag}}` — This will display the flag image.

### Advanced Formatting and Logic
To make the report look professional, we can use advanced features to format dates and filter our attendee list.

Click the **Inline Editor** to modify your document template. You can copy and paste these advanced tokens:

```
{{EventTitle}}
{{CountryName}}, {{Country}}
{{#picture CountryFlagUrl 56 42 Fit}}
Date (US): {{Date|format(d, en-US)}}
Date (DE): {{Date|format(d, de-DE)}}
{{Visitors = DataTable|filter(@value.AttendantType == "Visitor")}}
{{Speakers = DataTable|filter(@value.AttendantType == "Speaker")}}
{{Email}}
{{Visitors.FirstName}}
Total visitors: {{Visitors|count()}}
{{Speakers.FirstName}}
Total visitors: {{Speakers|count()}}

```

> **Tip:** You can use these tokens anywhere in the document to create personalized tables or summaries.

### Final Settings and PDF Output
1. Click the **Settings** tab (above the document editor).
2. In the **Output file type** options, select **PDF**.
3. Click **Save** to apply the changes.

| ![gif](https://github.com/user-attachments/assets/5b0c8d82-357d-4576-a346-85dfcf7b495d) |
|:--:|
| *Сreating a process in Plumsail Documents* |

## Step 5: Setting Up Email Delivery
The final step is to send the generated PDF to the client.
1. In the left sidebar, under your Process name, click the **Plus (+)** icon to add a **Delivery**.
2. Select **Email** (e.g., Gmail or Outlook) and connect your account.
3. Once connected, configure the following:
   * **To:** Use the `{{Email}}` token so the sender receives the file.
   * **Subject:** Enter a subject line (you can also use tokens here, like `Report for {{EventTitle}}`).
   * **Body:** Write a friendly confirmation message for the user.

<br>

<p align="center">
  <img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6568940a-3bba-421a-87f0-07e9836300f4" />
</p>

<br>

## Conclusion
You have now successfully built an automated system! Your form collects data, applies custom logic via JavaScript, and generates a formatted PDF report that is sent automatically via email.

**Happy automating!**
