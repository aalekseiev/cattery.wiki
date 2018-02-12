Welcome to the cattery wiki!

![Travis](https://travis-ci.org/aalekseiev/cattery.svg?branch=master)

Example of JSON:

<pre>
{
  "entity" : [ "com.murkino.domain.cat.VisibleCat", {
    "origin" : [ "com.murkino.domain.cat.StatedCat", {
      "origin" : [ "com.murkino.domain.cat.DescribedCat", {
        "origin" : [ "com.murkino.domain.cat.NamedCat", {
          "origin" : [ "com.murkino.domain.cat.IdentifiedCat", {
            "origin" : [ "com.murkino.domain.cat.RealCat", {
              "sex" : [ "com.murkino.domain.cat.sex.Male", { } ],
              "color" : [ "com.murkino.domain.cat.color.CatColor", {
                "value" : "ny 25"
              } ],
              "breed" : [ "com.murkino.domain.cat.breed.ScottishStraight", { } ],
              "birthDate" : [ 2018, 2, 12 ]
            } ],
            "identifier" : "33d48029-3642-4bd0-8a9a-5bfe6439dbc5"
          } ],
          "name" : "Demimur",
          "urlName" : "deminur"
        } ],
        "description" : "Just plain description"
      } ],
      "state" : [ "com.murkino.domain.cat.state.ProductionState", { } ]
    } ],
    "visible" : true
  } ]
}
</pre>