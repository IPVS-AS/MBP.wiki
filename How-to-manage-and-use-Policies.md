# Policies

Policies offer a way to give access rights to specific users, whereas the access can include the ability to read, write, edit, or delete entities of the MBP (e.g., Sensors, Sensor Data, Devices, Operators, ...). Once created, a policy can be attached to any entity of the MBP, defining for which users they are accessible. Furthermore, altering data is possible to increase privacy using so-called Policy Effects.

To create a new access policy, select "Policies" in the main menu.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/IPVS-AS/MBP/images/policies/policy-menu.png" alt="https://raw.githubusercontent.com/wiki/IPVS-AS/MBP/images/policies/policy-menu.png" width="1000">
</p>


As shown, a Policy can consist of two parts: 1) A policy condition, which defines which users are allowed to access an entity of the MBP, and 2) a policy effect, which allows to alter data to be shared to increase privacy. Policy effects are especially useful if someone wants to share their position but only want to share it with a specific accuracy, e.g., 500 meters. Adding a rounding modifier to the data so the specific position is not shown to other users can be achieved by the Policy effects. Policies follow a white list principle, which means you have to specifically give access to your entities, otherwise, only you have access to them.

## How to share entities of the MBP using Policies

### Create conditions

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/IPVS-AS/MBP/images/policies/policy-condition.gif" alt="policy cond" width="1000">
</p>

1. Select Conditions under the tab Policies
2. Select + to add a new Condition
3. Give the condition a name so you can reuse it later (for example if you want to use it in several policies)
4. A condition consists of "Rules" that can be combined using AND or OR operators. First, use the drop down menu to select on which basis you want to allow access. Currently, you can give users access based on their user name, their first name, or last name. Specifying the last name allows, for example, to give your whole family access with a single condition
5. In the second drop down menu, you can select a comparison operator, such as equals, not equals, begins with, and so on
6. After that, in the text field, you can specify the user(s) to give access to (e.g., by putting their user name, first name or last name).
7. Click on Register to create the condition

### Create Policy effect (optional)

Effects allow to alter shared data for privacy reasons.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/IPVS-AS/MBP/images/policies/policy-effect.gif" alt="policy effect" width="1000">
</p>

1. Select Effects under the tab Policies
2. Select + to add a new effect 
3. Give the effect a name so you can reuse it later (for example if you want to use it in several policies)
4. Select action type (currently only one type is available) Numeric Accuracy Modification
5. Set the accuracy, specifying how much the values should differ from the original values by specifying on which factor it should be rounded
6. Set the precisions, i.e., the number of digits to be shown (data is rounded accordingly)
7. Select register

### Create Policy

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/IPVS-AS/MBP/images/policies/policy-definition.gif" alt="policy definition" width="1000">
</p>

1. Select Policy Definitions under Policy
2. Select + to add a new policy
3. Give it a name, a description, select the previously created condition, the type of access (e.g., read or write), and (if applicable) the effect to alter data
4. Click of Register

## Use Policy

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/IPVS-AS/MBP/images/policies/policy-usage.gif" alt="policy usage" width="1000">
</p>

1. Create your entity using the + button (e.g., a device)
2. Fill out the specific form and select the created policy in the drop down menu (selection of multiple policies is possible. Warning: we do not check conflicts between policies)
3. Now the device is only visible for users specified by the policy