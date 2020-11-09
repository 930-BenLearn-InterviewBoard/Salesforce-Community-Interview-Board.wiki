## **PrepareTabComponent**

### View:
> * Parent component with a switch button for displaying Mock Interview or Mock Panel.

## Overview

The PrepareTabComponent is used to display either the Mock Interview or Mock Panel based on the switch button.

### Attributes: 
> * name="panelInterviewSwitch" type="boolean" default="false" - Shows Mock Interview when false and Mock Panel when true using an <aura:if> tag.

### Nested Child Components
> * CreateMockInterview.cmp
> * MockInterviewPrepareWithFlowLaunch.cmp
> * CreateMockPanel.cmp
> * MockPanelLauncher.cmp
