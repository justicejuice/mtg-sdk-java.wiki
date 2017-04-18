# Filter Api

## Introduction

This page shows the purpose and usage of the Filter API. The original `mtg-sdk-java` supports a filter mechanism which allows the developer to add URL query parameters to the URL. The developer has to know all the possible parameters and restrictions though. The Filter API's main goal is to provide a fluent and readable way for developers to query against the magicthegathering.io API. 

## Usage
The usage of the Filter API requires three small steps:
1. Create the Filter
2. Chain together some Filter queries
3. Pass the filter to `CardAPI`

For Example:
    `Filter filter = new Filter(); // Step 1`
    `filter.byName("Nissa").or("Jace").nextFilter().byConvertedManaCost("5").end(); // Step 2`
    `CardAPI.getAllCards(filter); // Step 3`

## Implemented filter