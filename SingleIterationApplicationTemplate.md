This component handles the selection of an _Iteration_ if there are many opened. If the user closes all opened _Iteration_ while being inside an application, this component will automatically ask the user to open an _Iteration_.

All application that works with only one _Iteration_ at the time should use that component.
For example: 

```
@inherits SingleIterationPageTemplate
<SingleIterationApplicationTemplate IterationId="@this.RequestedIteration">
    <Body>
        <ModelDashboardBody />
    </Body>
</SingleIterationApplicationTemplate>
```

The _SingleIterationPageTemplate_ provides the **RequestedIteration** property and set the **Authorize** attribute

