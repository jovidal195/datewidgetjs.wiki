# Initializing the Date Widget

## Overview
The Date Widget is a customizable JavaScript component that allows users to select predefined date ranges. It is designed to be easily integrated into web applications and provides localization support. This guide explains how to initialize the widget correctly.

## Installation
To use the Date Widget, ensure you have included the necessary JavaScript file in your HTML page:

```html
<script src="dateWidget.js"></script>
```

## Basic Initialization
You can initialize the Date Widget by creating a new instance of `DateWidget` and passing the container selector along with optional configuration options:

```javascript
const dateWidget = new DateWidget("#date-container", {
    title: "Your title",
    idPrefix: "a_prefix",
    defaultPeriod: "1 mois",
    referenceDateSelector: "#reference-date",
    locale: "en"
});
```

## Configuration Options
The `DateWidget` constructor accepts an optional configuration object with the following properties:

- **title** (*string*, optional): The title displayed above the date inputs.
- **idPrefix** (*string*, optional): A prefix for the generated input fields to ensure uniqueness.
- **defaultPeriod** (*string*, optional): The default date range applied when the widget loads (options are, `"1 mois"`, `"3 mois"`, `"dernier trimestre complet"`, `"1 an"` and `"Tout"`).
- **referenceDateSelector** (*string*, optional): A selector pointing to an element containing the reference date. If not provided, the current date is used.
- **locale** (*string*, optional): The language setting for the widget. Supports `"fr"`, `"en"`, `"de"`, `"es"`, and `"it"`.

## Example Usage
### Example 1: Default Configuration
```javascript
const dateWidget = new DateWidget("#date-picker-container");
```
This creates a widget with default settings and uses the current date as a reference.

### Example 2: Custom Configuration
```javascript
const dateWidget = new DateWidget("#date-range", {
    title: "Report Date Selection",
    idPrefix: "custom_report",
    defaultPeriod: "3 mois",
    referenceDateSelector: "#custom-reference",
    locale: "fr"
});
```
This initializes a widget with a custom title, French localization, and a predefined three-month period.

## Summary
Initializing the Date Widget is straightforward and flexible. By configuring the available options, you can tailor its behavior to match your application's requirements. Ensure that the necessary dependencies are included and that the widget is instantiated after the DOM has loaded.
