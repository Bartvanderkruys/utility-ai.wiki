The Overlay UI is a run-time analysis tools provide information about the decision making process of every agent in the system during run-time. The tool is divided into four panels with an extra panel that is docked to the property and action panels. This page explains the functionality of each panel.

### Agent Panel
The agent panel displays each agent in the system. Clicking on an agent UI element selects the agent. When an agent is selected, all properties, considerations and events are displayed in the overlay UI. If a character indicator prefab is placed on the agent's game object, it will be displayed in the game world. Clicking the pause icon pauses the agent. Clicking it again unpauses the agent.

### Event Panel
The event panel displays the current action and action timer of the selected agent. It also shows a history of actions that were performed by the agent. The event panel also shows the current utility speed and provides buttons for adjusting the utility speed or pausing the simulation.

### Action Panel
The action panel displays all available actions of the selected agent. Each action is represent by its name, the utility score of when it was last evaluated, and a immutable slider which visualizes the action score of the action. Clicking an action opens the consideration panel for that action. The consideration panel shows all properties that are assigned to the action.

### Property Panel
The property panel displays all properties of the selected agent. Each property is represented by its name, the normalized property score, and a slider which visualized the normalized property score of the property. The slider is mutable or immutable depending on if the property has been made modifible in the property component. Clicking a property opens the consideration panel for that property. The consideration panel shows all actions in which the property has been assigned.

### Consideration Panel
The consideration panel shows the utility value of properties. There are two consideration panels, one is connected to the action panel and the other is connected to the property panel. The consideration panel that is connected to the action panel shows the utility value of properties that are assigned to the action. The consideration panel that is connected to the property panel shows the utility value of the selected property assigned to different actions. When selecting a consideration element, the consideration panel displays the utility curve of the selected consideration. Two lines cross the consideration panel: a red vertical property indicator, and a green horizontal utility indicator. These lines simple visualize the current property and utility scores on the utility curve.

