The MBP enables the simple realization of IoT applications, such as heating, ventilation, air conditioning (HVAC) systems, by allowing users to create rules for their IoT environments, in a straightforward and event-condition-action fashion.
By defining rules, users are able to specify how to react to pre-defined events that might occur within their IoT environments. 

Such rules can be defined on the **graphical rule modeling tool** of the MBP. The efficient and timely data processing are assured through underlying complex event processing (CEP) technologies. The following gives an overview on how to create and start evaluing user-defined rules.

Each rule, which is called `rule definition`, consists of a `rule condition` and a set of `rule actions`.

## 1. Rule Conditions

![rules](https://user-images.githubusercontent.com/44437898/98562954-ea8fa800-22aa-11eb-8a44-e066b9f9ae55.gif)


Once you have registered at least a sensor, you can create a rule condition as follows.

1. in the `Main Navigation`, select `Rules > Conditions`, and press the `'+' button` to add a new rule condition. 
2. provide a `name` and a `description` for the condition and press `Next`.
3. To create the condition pattern, choose a data source (i.e., a registed sensor) from the drop-down option `Sensors` on the right. Drag the selected sensor and drop it on the indicated area.
![Screenshot 2020-11-09 at 16 46 56](https://user-images.githubusercontent.com/44437898/98563361-612ca580-22ab-11eb-93bd-31f265f3d3b8.png)


4. in the box `Conditions & Aggregation` choose `Event` and the available event `event_0`. Click on the `=`sign to change to the desired operator (e.g., `=`,`>`,`<`). Finally, provide the value to be compared and press `next`.

![Screenshot 2020-11-09 at 16 47 28](https://user-images.githubusercontent.com/44437898/98563368-625dd280-22ab-11eb-8c77-2a572a062d4d.png)


5. in this last step, the generated CEP query, which will be evaluated by the Esper CEP engine. If necessary, you can refine the query as you wish. Press `Finish`.

![Screenshot 2020-11-09 at 16 47 51](https://user-images.githubusercontent.com/44437898/98563370-64279600-22ab-11eb-8fe5-3c43d9c5b4a4.png)


## 2. Rule Actions

[[gifs/rule-action-and-definition.gif | Creating a rule action and a rule definition]] 
![action](https://user-images.githubusercontent.com/44437898/98564755-098f3980-22ad-11eb-8a12-532fd4c7aac1.gif)

Currently there are three types of actions available: (i) an actuator action, (ii) an IFTTT webhook, and (iii) a component deployment. Once you have registered at least an acuator, you can create a rule action as follows.

1. in the `Main Navigation`, select `Rules > Actions`, and press the `'+' button` to add a new rule action.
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

After creating Rule Conditions and Rule Actions, the Rule Definitions can be defined, connecting the conditions with one or more actions. The rule definitions are created as follows.

1. in the `Main Navigation`, select `Rules > Definitions`, and press the `'+' button` to add a new rule action.
2. fill in the name of the condition, select the condition to be used and one or more actions that should be triggered once the condition evaluates to true. Multi-selection is possible in the drop-down menu.

![Screenshot 2020-11-09 at 17 00 01](https://user-images.githubusercontent.com/44437898/98564756-0ac06680-22ad-11eb-9ad5-5e339e30ca4f.png)
[[images/rule-tool-definition.png | Creating a rule definition]]

3. Activate the rule by toggling the `Active` button.
4. Once a rule is triggered, the counter `Runs` is incremented.
