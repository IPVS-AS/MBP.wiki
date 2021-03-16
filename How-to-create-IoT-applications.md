The MBP enables the simple realization of IoT applications by allowing users to create **rules** for their IoT environments. By defining rules, users are able to specify how their environments should react to pre-defined events that might occur.

<p align="center">
	<img alt="ruled-based IoT application data flow" src="https://github.com/IPVS-AS/MBP/wiki/images/ruled-based-IoT-application/ruled-based-IoT-application.png" width="550">
</p>

An example of an IoT application that can be realized with the MBP is a heating, ventilation, air conditioning (HVAC) system, in
which the temperature of a room is continuously monitored in order to recognize and react when the temperature goes outside the thermal comfort zone (e.g., between 20°C and 22° C).

We can create rules to implement this IoT application in the form of event-condition-action rules, for example:

* `event`:  temperature value of a temperature sensor
* `condition`:  “is temperature value above the thermal comfort zone (temperature > 22 °C)?”
* `action`: if the condition is true, send control commands to switch on a cooler fan

<p align="center">
	<img alt="ruled-based IoT application data flow" src="https://github.com/IPVS-AS/MBP/wiki/images/ruled-based-IoT-application/rule-example.png" width="550">
</p>

In this way, a room temperature can be automatically regulated based on user-defined conditions and continuous sensor measurements.

Such rules can be defined on the `graphical rule modeling tool` of the MBP. The following gives an overview on how to create and start evaluating user-defined rules.

Each `rule`, which is called `rule definition` in the MBP, consists of a `rule condition` and a set of `rule actions`. To create a rule, follow these steps:

> 1. [Create rule condition](#1-rule-conditions)
> 2. [Create rule action](#2-rule-actions)
> 3. [Create rule definition](#3-rule-definition)

---

## 1. Rule Conditions

![rules](https://github.com/IPVS-AS/MBP/wiki/gifs/RuleCondition.gif)


Once you have registered at least a sensor, you can create a rule condition as follows.

1. in the `Main Navigation`, select `Rules > Conditions`, and press the :heavy_plus_sign: `button` to add a new rule condition.
2. provide a `name` and a `description` for the condition and press `Next`.
3. choose a registered sensor from the drop-down option `Sensors` on the right. Drag the sensor and drop it on the area `Please drop events here`.
![Screenshot 2020-11-09 at 16 46 56](https://user-images.githubusercontent.com/44437898/98563361-612ca580-22ab-11eb-93bd-31f265f3d3b8.png)

<p align="center">
	<img width="669" alt="ruled-based IoT application data flow" src="https://github.com/IPVS-AS/MBP/wiki/images/ruled-based-IoT-application/Rule3.png" width="550">
</p>



4. in the box `Conditions & Aggregation`, choose `Event` and the available event `event_0`. Click on the `=` sign to change to the desired operator (e.g., `=`,`>`,`<`). Finally, provide the value to be compared and press `next`.

![Screenshot 2020-11-09 at 16 47 28](https://user-images.githubusercontent.com/44437898/98563368-625dd280-22ab-11eb-8c77-2a572a062d4d.png)

<p align="center">
	<img alt="ruled-based IoT application data flow" src="https://github.com/IPVS-AS/MBP/wiki/images/ruled-based-IoT-application/Rule4.png" width="550">
</p>


5. in `Refinement`, the generated CEP query is shown, which will be evaluated by the Esper CEP engine. If necessary, you can refine the query as you wish. Press `Finish`.

![Screenshot 2020-11-09 at 16 47 51](https://user-images.githubusercontent.com/44437898/98563370-64279600-22ab-11eb-8fe5-3c43d9c5b4a4.png)

<p align="center">
	<img alt="ruled-based IoT application data flow" src="https://github.com/IPVS-AS/MBP/wiki/images/ruled-based-IoT-application/Rule5.png" width="550">
</p>


## 2. Rule Actions

![action](https://user-images.githubusercontent.com/44437898/98564996-5b37c400-22ad-11eb-88f1-7c6d05a0cc72.gif)

![rules](https://github.com/IPVS-AS/MBP/wiki/gifs/RuleAction.gif)

Currently, there are three types of actions available:

* an actuator action: in case a rule is triggered, a registered actuator execute an action.
* an IFTTT webhook: in case a rule is triggered, the MBP send a message to IFTTT, trigger the webhook (https://ifttt.com/maker_webhooks), and the action specified on the IFTTT platform is executed.
* a component deployment: in case a rule is triggered, an actuator or a sensor defined is installed.

Once you have registered at least an actuator, you can create a rule action of type `actuator action` as follows.

1. in the `Main Navigation`, select `Rules > Actions`, and press the  :heavy_plus_sign: `button`.
2. select action type `Actuator action`, fill in the attributes and press `Register`.
3. Test action by pressing `Test Action` button. This triggers the actuator by sending the following message to the actuator's topic:

```json
{
   "data": "",
   "rule_id": "",
   "rule_name": "",
   "rule_action_id": "",
   "action": "",   
   "cep_output": {},
   "actuator_id": "",
   "rule_action_name": ""
}
```

## 3. Rule Definition

After creating `rule conditions` and `rule actions`, the `rule definitions` can be defined, which connect conditions to one or more actions. The rule definitions are created as follows.

1. in the `Main Navigation`, select `Rules > Definitions`, and press the :heavy_plus_sign: `button`.

2. give a name to the rule, select the condition to be used and one or more actions that should be triggered once the condition evaluates to true. Multi-selection is possible in the drop-down menu.

   <p align="center">
   	<img alt="ruled-based IoT application data flow" src="https://github.com/IPVS-AS/MBP/wiki/images/ruled-based-IoT-application/rule-definition-dialog.png" width="500">
   </p>


3. Activate the rule by toggling the `Active` button.
4. Once a rule is triggered, the counter `Runs` is incremented.
