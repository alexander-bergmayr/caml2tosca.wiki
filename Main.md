## Combining [UML](http://www.omg.org/spec/UML/) and [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html)

_caml2tosca_ aims at bridging the gap between [UML](http://www.omg.org/spec/UML/) and [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html). From an [UML](http://www.omg.org/spec/UML/) perspective this is beneficial because it allows the resource provisioning for [UML](http://www.omg.org/spec/UML/)-based deployments within an [UML](http://www.omg.org/spec/UML/) environment. At the same time, [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html)-based deployments can be considered in the light of [UML](http://www.omg.org/spec/UML/), thereby, gaining insights into the components manifested by deployed artifacts and how they are realized from a structural viewpoint. As the deployment viewpoint is provided by both languages, it favors its use in a mapping process. [CAML](https://github.com/alexander-bergmayr/caml) provides lightweight extensions to [UML](http://www.omg.org/spec/UML/)'s deployment language, which allows engineers in modeling cloud-based deployment topologies directly in [UML](http://www.omg.org/spec/UML/) and refine them towards a target cloud environment. As a result, we exploited [CAML](https://github.com/alexander-bergmayr/caml) as a bridge between [UML](http://www.omg.org/spec/UML/) and [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html).  

### Automated translation between [UML](http://www.omg.org/spec/UML/) and [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html)

#### caml2toscaTypes

Translates deployment types defined by [CAML](https://github.com/alexander-bergmayr/caml) into corresponding [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html) types.  

#### caml2toscaTemplates

Translates concrete software deployments modeled by [CAML](https://github.com/alexander-bergmayr/caml) into corresponding [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html) templates.

#### caml2toscaUtil

Provides a utils package to produce XML-specific types, such as _QName_.

#### How to execute the transformations

##### Required Eclipse plugins

* ATL, ATL EMFTVM, UML2 all of them can either be installed from the Eclipse marketplace or the update site of your Eclipse distribution. We recommend to use Eclipse Luna Modeling distribution.
* CAML plugins, which are located [here](https://github.com/alexander-bergmayr/caml/tree/master/eclipse-plugins).
* _caml2tosca_ plugins, which can be found in this [directory](https://github.com/alexander-bergmayr/caml2tosca/tree/master/plugins).  

##### Project in your local workspace       

Having installed all the required plugins you can run the _caml2toscaTemplates_ transformation on a [UML](http://www.omg.org/spec/UML/)/[CAML](https://github.com/alexander-bergmayr/caml)-based software deployment model. Make sure that you use the _Package Explorer_ view. Right click on your software deployment model and select _Run caml2tosca_. The produced [TOSCA](http://docs.oasis-open.org/tosca/TOSCA/v1.0/os/TOSCA-v1.0-os.html) template is serialized into the same directory as the original [CAML](https://github.com/alexander-bergmayr/caml) model. Probably you need to refresh the directory if it does not appear immediately. 