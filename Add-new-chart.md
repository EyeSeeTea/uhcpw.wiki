1 - Create the chart in the VisualizationSeed file.

Follow the next structure as an example. Info notes can be gotten from charts doc.

**Important**: Set if the chart is comparative or has minCountries or has maxCountries

```typescript
export const visualizationsSeed: Record<string, VisualizationExtra> = {
 iRWXr9Ql9B5: {
        categoryName: "Financial Hardship",
        info: {
            infoNotes: [
                "Catastrophic health spending refers to the share of households with out-of-pocket payments greater than 40% of household capacity to pay for health care.",
            ],
            sourceName: "WHO Barcelona Office for Health Systems Financing",
            sourceLink: "",
        },
        maxCountryFilter: 5,  (Optional)
        minCountryFilter: 2 , (Optional)
        isComparative: false, (Optional)
    }
}
```

2 - Add customizations by chart if required in the visualizationCustomizations file

example:

```typescript
export const visualizationCustomizations: VisualizationCustomization = {
    iRWXr9Ql9B5: {
        title: { text: "" },
        legend: { enabled: false },
        allSeries: { color: "#354498" },
    },
};
```

It's possible that would be necessary to edit infrastructure to allow new customizations.
Advise: always that be possible follow Highcharts syntax

3 - Test the chart

4 - Test download feature comparing with download in Excel from dhis2