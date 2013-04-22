# Query Files
The standard query file used for analysis lies in the emlab-generation subfolder and is named `queries.properties`, however other query files can be defined in the configuration scripts (`scriptConfigurations.cfg` and `rConfig.R`). In principle, two types of queries can be formulated (strictly speaking more, but the analysis scripts are only prepared for these two types): **Simple Queries** which have a single result per tick (time value), but which may nonetheless be composed by several values (e.g. the installed capacities of all technologies) and **Table Queries** which have multiple results per tick (e.g. a table with power plants in each line, and values of these power plants defined in the columns). The basic layout of the configuration file is as follows (the double quotes " are mandatory):

    "Query_Name1", "Query_Object1", "Query1",
    
    "Query_Name2", "QueryObject2", "Query2",
    
    
Where table queries need to be signified by a preceding 'TABLE_' in the Query_Name field. The QueryObject is optional (will be explained in detail for the SimpleQueries) and the queries need to be written in Gremlin.

## Simple Queries
There are two types of simple Queries: those with multiple values per query, and those with a single value. Those with multiple values have a result format of:

    [[Key1, Value1],[Key2, Value2],[Key3,Value3],...]

And can easily be formulated with the help of the Query_Object fields. And example of a query of power plant plant capacities is given to demonstrate the principle:

    "CapacityinMW", "PowerGeneratingTechnology", "capacity= v.in().filter{(it.dismantleTime > tick) 
    && ((it.constructionStartTime + it.actualPermittime + it.actualLeadtime) <=
    tick)}.sum{it.actualNominalCapacity}
    if(capacity == null) capacity = 0
    [v.name, capacity]",

However, more complicated queries can be formulated without the Query_Object field, and by manually initiating an empty list, and adding the subresults to the final result (the square brackets around className... need not be seperated by a `, this is only due to the layout problems with Github):
    
    "FuelPricesPerGJ", "DecarbonizationModel", "fuels = g.idx('__types__'[`[className:'emlab.gen.domain.technology.Substance']`]`.filter{it.name != 'Electricity' && it.name != 'CO2'}
    result = []
    for(v in fuels){
      price = v.in('SUBSTANCE_MARKET').in('MARKET_POINT').filter{it.time == tick}.collect{it.price};
      density = v.energyDensity;
      inGJ = price[0] / density;
      result.add([v.name,inGJ]);}
      return result",

Finally, simple queries with only one return value can be used by not returning a `[[Key1, Value1],[Key2, Value2],[Key3,Value3],...]`, but simply a single `Value`:

    "CO2Emissions_inTonpA", "", "plants = g.idx('__types__')[`[className:'emlab.gen.domain.technology.PowerPlant']`].filter{((it.constructionStartTime + it.actualPermittime + it.actualLeadtime) <= tick) && (it.dismantleTime > tick)};
    emissions = plants.collect{f.calculateCO2Emissions(it, tick)}.sum();
    return emissions;",
