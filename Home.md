Processor Framework is, as the name implies, a Framework and as such should be used as dependency for mods. 

### Adding processing to a building
The processor framework is a component and needs to be added in the `<comps></comps>` node. It is meant to be added to buildings but it does also work on other things (please dont do what I did and use the comp on a muffalo).

```xml
<comps>
  <li Class="ProcessorFramework.CompProperties_Processor">
    <showProductIcon>true</showProductIcon>
    <barOffset>(0.0, 0.25)</barOffset>
    <barScale>(1.0, 1.0)</barScale>
    <independentProcesses>true</independentProcesses>
    <parallelProcesses>true</parallelProcesses>
    <colorCoded>false</colorCoded>
    <capacity>25</capacity>
    <processes>
      <li>Beer</li>
      <li>Test</li>
    </processes>
  </li>
  <li Class="CompProperties_Forbiddable"/>
</comps>
```
