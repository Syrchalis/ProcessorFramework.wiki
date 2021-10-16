Processor Framework is, as the name implies, a Framework and as such should be used as dependency for mods. 

### Adding processing to a building
The processor framework is a component and needs to be added in the `<comps></comps>` node. It is meant to be added to buildings but it does also work on other things (please dont do what I did and use the comp on a muffalo).

```xml
<comps>
  <li Class="ProcessorFramework.CompProperties_Processor">
    <showProductIcon>true</showProductIcon>
    <barOffset>(0.0, 0.25)</barOffset>
    <barScale>(1.0, 1.0)</barScale>
    <independentProcesses>false</independentProcesses>
    <parallelProcesses>false</parallelProcesses>
    <colorCoded>false</colorCoded>
    <capacity>25</capacity>
    <processes>
      <li>Beer</li>
    </processes>
  </li>
  <li Class="CompProperties_Forbiddable"/>
</comps>
```
`showProductIcon` locally controls if the product icon(s) are shown for this object.

`barOffset` and `barScale` control the progress bar that is displayed

`independentProcesses` allows stacks to be processed seperately, so a stack of ingredients added earlier will be completed and able to be extracted as product earlier than a stack that was added later - if disabled stacks and progress merge like vanilla wort/beer

`parallel processes` enables different types of processes to run at the same time - if disabled only one type of process can run at once

`colorCoded` lets processDefs control the second color of buildings, the color needs to be set per process

`capacity` is now defined per comp instead of per process and all processes share it - processes have a new field `capacityFactor` which controls how much space they take up

`processes` is a list of all processDefs the comp uses - as with other defs the defName is what is required here