# Configure static filters

## **About static filters**

Static filters allow users to further filter the issues displayed by the rich filter gadgets. Once configured, rich filter controller gadgets can display static filters as buttons. When a static filter button is selected in a rich filter controller gadget, all the other gadgets in the same dashboard and, based on the same rich filter, apply the JQL of the static filter.

![Dashboard with static filter buttons controlling issue display in Rich Filters for Jira Dashboards.](/cms_trial/assets/a62f7a00-c8be-4124-b078-afa34573d7af.png)

## **Static filters key attributes**

You can add new and see existing static filters and their configuration in the **Static Filters** section of your rich filter.

![Static Filters section of rich filter showing existing filters and configuration in Rich Filters for Jira Dashboards.](/cms_trial/assets/705144a2-3555-4247-b688-2de177620ae6.png)

The **key attributes** of a static filter are:

| **Attribute** | **Description** |
| --- | --- |
| **Name** | Each static filter has a name used to identify and display it. The name is mandatory and must be unique among the static filters within the rich filter. |
| **Color** | The selected color will display related values in rich filter gadgets (for example, the *Rich Filter Simple Gauges* gadget). |
| **JQL** | The **JQL** query defines the filtering condition of the static filter. |

### **Adding and editing static filters**

The*Static Filters* section of your rich filter lets you perform the following operations:

### **1. Add a new static filter**

1. Click **Create static filter** at the top right of the screen.

![Create Static Filter button at top right of rich filter configuration in Rich Filters for Jira Dashboards.](/cms_trial/assets/7ce6806a-8f74-45fc-bc8b-66d2f98a139c.png)

1. Type a **Name** and a **JQL** for your static filter and optionally change its color, then click **Create**.

![Create Static Filter dialog with Name, JQL, and color options in Rich Filters for Jira Dashboards.](/cms_trial/assets/bb89572a-04cb-43f0-bb63-a09213d13931.png)

You can add up to 300 static filters in each rich filter.

### 2. **Edit the JQL of a static filter**

Click the **Edit** (▢) icon next to the static filter.

![Edit icon (pencil) next to a static filter name in Rich Filters for Jira Dashboards.](/cms_trial/assets/b12d3605-500e-4139-85f3-da524e5b4980.png)

### 3. **Delete a static filter**

Click the **Delete** (▢) icon next to the static filter.

![Delete icon (trash) next to a static filter name in Rich Filters for Jira Dashboards.](/cms_trial/assets/03887fbc-82e8-462b-a9c8-0179fde2310a.png)

### 4. **Reorder the static filter**

Hold the pointer over the **Grid** (▢) icon, then drag the static filter up or down to its new position.

![Grid icon next to static filter for reordering filters by dragging in Rich Filters.](/cms_trial/assets/aff2d808-3a49-40e9-8ebb-471a036e175e.png)

Controller gadgets display this rich filter's static filters, shown in the default order configured in this section.