# Smart Dialogue Creator

This plugin is designed for convenient and rapid creation of dialogue scripts.


# Global Settings

These can be found in the project settings under the **Game - Smart Dialogue Settings** tab.

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/eb8e1f16-1b6e-43b1-a000-e8975416da35)

Here are the system settings for dialogues (they change the global behavior of the system):
**Character Data Asset** - the asset of all characters used in the project (more on this below).

**Public vars Data Asset** - the asset of all public variables used in the project

Control settings:

**Cooldown Phrase Skip** - Timeout after skipping one dialogue, for skipping the next one.

**Can Skip Hold** - Whether a dialogue can be skipped by holding a button.

**Skip Dialogue Hold Duration** - The time required to hold the skip button to skip a cutscene or block of dialogues.

**... Keys** - arrays of buttons for controlling the dialogue

And editor settings: 

- **Player Scroll Width** - the width of the dialogue player's text in the editor (in DEBUGGING MODE)

- **Duration symbols per second** - Calculation of the phrase display time. The duration of phrases is set when selecting the context menu item Set Duration of Phrases. For example, if 15 symbols per second is specified, then for a phrase of 60 symbols, the Duration will be set to 60/15=4.0

- **Min auto duration phrase** - Minimum display time for a phrase. For short phrases. The duration of phrases is set when selecting the context menu item Set Duration of Phrases. For example, if 2 is specified, then for a phrase of 20 symbols, the Duration will be Max(60/15=1.33, 2.0) = 2.0. This value is also used only for the editor.

**Attention!** The duration of phrases does not change immediately for all dialogues. This value is used only for the editor, taken for automatic setting of the duration of phrases in the branch using the context menu.

- **Clipboard to Phrase** - setting for pasting text from the clipboard into the phrase text field. The setting is changed in the editor, but it is also present here. 

- **Phrase Editing Mode** - this setting allows you to immediately start editing the text when selecting a phrase. The setting is changed in the editor, but it is also present here.


# Character Data Asset

An asset containing a database of all characters. It can be created by right-clicking in the content browser and selecting **Smart Dialogue->Character Data Asset**

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/d46a0aef-b6bf-4bc5-90a5-fe27dd976327)

Opening the asset will launch the **Characters Editor**


# Characters Editor

The editor is designed for creating, linking, and categorizing character entities used in dialogues.

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/70dc4004-0700-46f3-ad77-983800e99247)

1. **Toolbar Panel** - contains buttons for creating a category (Add Category) and a character in the selected category (Add Character). Also located is the data validation button (Validate), pressing which outputs errors (or All Ok) in the Output Log

2. **Categories** - the list of all categories. Right-clicking in this panel allows you to add or delete a category.

3. **Workspace** - the working area. Here, all characters in the selected category are displayed.

![DragDropCharacters](https://github.com/NIK0666/SDC_Documentation/assets/11288703/f28f767d-9d4d-4712-abac-19b61e8b6fb0)

- Dragging allows you to change the order of characters in a category.

- You can change a character's category by dragging it to another category list item. 

- Right-clicking on a character allows you to duplicate or delete a character, and right-clicking on an empty area allows you to add a character. 

- Triple-clicking the left mouse button on a category title allows you to rename the category.

4. **Details** - when a character is selected, their parameters are displayed here.

- **Character Id** - the unique identifier of the character (in English letters, without spaces)

- **Character Name** - the character's name (localized text)

- **Character Icon** - the character's portrait 

- **Name Color** - the text color of the character's name (used in the dialogue player in the editor)

- **Phrase Color** - the background color of the character's phrase (used in the editor, the background color of phrase nodes)

- **Variables** - an object with a set of the character's variables (I will remove this parameter from visibility later)

- **Character Asset** - ACharacter asset of the character used in the game.

Also, next to the **Details** tab, there is a **Variables** tab (written about here).


# Public Vars Editor

The editor is designed for creating global variables that for some reason cannot be attributed to specific characters and can be used to record some global states of the game.

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/34286a95-22ae-4027-a7b4-3ce82e22f88b)

- On the left is the list of categories. Right-clicking in this panel allows you to add or delete a category.

- On the right is the list of category variables **Variables** (more on this below)


## Variables

The control panel for variables. It is present in the public variables editor, in the character editor, and in the dialogue editor. 

If no variable set is created, the panel looks like this:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/ee18f0ad-04a8-40fc-987f-0cd8b9ffa2db)

Clicking the Create Variables Set button creates an empty variable set and activates the Add Variable button. The Remove Variables Set button allows you to delete the variable set.

Clicking on Add variable opens a dialog box for creating a variable

![VariablesAdd-20231017-140213](https://github.com/NIK0666/SDC_Documentation/assets/11288703/ad0f16c9-3096-43dc-9250-3b112fb82d6a)

You need to enter a name for the variable being created. There is also a dropdown list where you need to select the type of variable

After creation, a new entry appears in the list. 

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/f81931f2-dec8-4ea2-8b9a-1a89266bdee4)

Here you can:

1. Change the type of variable

2. Change the name of the variable

3. Set the default value of the variable

4. Delete the variable from the set


# Smart Dialogue (asset)

An asset containing the dialogue graph. It can be created by right-clicking in the content browser and selecting **Smart Dialogue->Smart Dialogue**

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/acb05a1a-0ea4-4c67-8f9d-86ca288ff1cb)

Opening the asset will launch the **Smart Dialogue Editor**


# Smart Dialogue Editor

The editor is designed for creating dialogue scripts.

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/02083922-2956-4bfc-9ee1-9dffbd470aea)

The editor has several modes (1):

- **EDITING** - dialogue creation mode.

- **DEBUGGING** - dialogue playback and debugging mode.

- **SEQUENCE** - mode for linking cutscenes with dialogue branches.

In all modes, the graph field is displayed in the editor (2).

## Graph

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/398b142a-c6fc-40eb-91b2-7e96b1d8ac59)

Node execution is typical for blueprints, logic is performed from left to right. Each node has one input and may have one or two outputs (or no outputs at all).

Each type of node has its own icon. Node names can be renamed by selecting the node and double-clicking the title (or pressing F2):

![RenameNode](https://github.com/NIK0666/SDC_Documentation/assets/11288703/f5cd8391-8da4-470d-bf8a-954967e8f6e1)

A group of nodes can be combined with a comment block:

![CommentNodes](https://github.com/NIK0666/SDC_Documentation/assets/11288703/cbe7791e-fe12-4cbf-8647-a0e7de65da7b)

Pressing the Delete key deletes the selected nodes.

The Ctrl+Z and Ctrl+Y shortcuts undo or redo the last action.

You can copy, cut, duplicate, and delete selected nodes 

Right-clicking on an empty area of the graph opens a list of nodes that can be created.

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/be0d3324-114c-4c55-9691-37a4f9171757)

## List of Dialogue Graph Nodes

### Hub

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/5cb981bb-0527-4d70-b60b-27ef51e80d06)

  - This node is the ancestor of all other nodes, except for **Change Started**, **Jump To**, and **Simple Event** nodes. 

  - The execution of this node and its descendants starts at the input and continues at the output.
  
  - It can have as many inputs and outputs as desired.
  
  - It can be useful for connecting several dialogue branches into one point, sometimes as a starting hub. But mostly you will not use it. 
  
  - Right-clicking allows you to choose the starting point for executing the dialogue from the selected node.

### Branch

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/85c393c3-044d-46ae-a451-e4aa90b4d037)

- The main node for creating dialogues. In 90% of cases, you will use it. 

- Contains a replica for display in the player's list of response options. In this case, the screen shows two dialogue branch nodes. And during dialogue playback, the player will see two replicas:

  - The first phrase displayed in the list of response options.

  - The second phrase displayed in the list of response options.

- When a player selects a replica, phrases are played sequentially. More about them in the section below.

- When all phrases have finished playing, the dialogue execution moves on to Next

- Double-clicking in the phrase area of the replica, or with the node selected and hovering over the phrase and pressing F2, activates the replica editing mode

- The node can contain **Level Sequence** (you can read about working with sequences within the plugin _here_)

### Phrase

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/bfc5cbbe-3d24-4daf-9eda-68e715365f7a)

- This is a **subnode**, so it is absent from the main node list. It can be created inside the **Branch** node or its descendants.

- Right-clicking on the **Branch** node opens a menu through which you can create a new phrase. Here you need to select the character who speaks it. 

![AddPhrase](https://github.com/NIK0666/SDC_Documentation/assets/11288703/84aa9a43-0b5a-469e-b66f-6145bb3f9000)

- Characters who have already been present in the dialogue are displayed in the main list

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/060351d7-1cad-47e3-9c09-72ee415529bd)

- With the EDITING mode Clipboard To Paste toolbar option enabled, when creating a new phrase, the text from the clipboard is written into the text of the phrase node (more in EDITING mode)

- With the EDITING mode Phrase editing mode toolbar option enabled, when selecting a phrase, text editing is immediately enabled (more in EDITING mode)

- You can drag phrase nodes between each other (change the order)

- You can copy **Ctrl+C**, cut **Ctrl+X**, paste **Ctrl+V**, duplicate **Ctrl+D**, delete **Del** phrases.

### One Phrase

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/422a27be-f5da-4421-9b87-c3efc25b2983)

- The node is inherited from Branch. Designed for playing one phrase.

- The header of the node has a boolean switch (blue or gray icon). 

  - When enabled, during node playback, one of all phrases is randomly selected and then execution continues. Next time, a phrase is again randomly selected (but not the last one selected, if there are more than one).  

  - When disabled, during node playback, the first phrase is selected at first. On the next call, the second phrase is selected. When the list ends, the first phrase is selected again.
 
### Choice Hub

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/a7ad0ea2-1c88-4103-826d-9cf16b063e75)

- This node serves to identify the choice point. Branches connected after this node will be displayed in the selection.

- The list is sorted depending on the Y position of the node following the Choice Hub. However, there's a nuance. When retrieving the list of branches, **Index Proprity** of the branch is checked first, and then the Y position.

- The node also contains **Level Sequence** for cyclic animation.

- Contains the **Show One Answer** option, which, when enabled, shows a single valid branch connected to the node in the selection list. If the boolean is not enabled, the last branch executes automatically. 

### Jump To

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/661ab446-70e5-451f-937a-10fdb6a0644d)

- It does not have an output pin.

- This node allows you to jump to another node, as if you had just drawn a connection from one node to another. In the image below, in both cases, the transition from branch 0 to branch 6 will occur:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/27410e4a-8704-4204-bd5f-6b461a72069e)

- Double-clicking on a **Jump To** node type focuses the graph on the target node.

- Right-clicking on the node allows you to select the option to clear the target node.

### Change Started

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/706ce02b-d362-4386-8eaf-46e771f1e5f8)

- This node also has no output pin. Double right-clicking on the node focuses the graph on the target node, and right-clicking allows you to select the option to clear the target node.

- The node allows you to set the starting **Hub** node for launching the dialogue from this node in the next execution.

### Instructions

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/c6af74d7-0d02-4652-95b4-ef86b171047b)

- This node can be used to change the values of variables.

- It also allows for manipulation of **quests** and **items** (I will write about this separately).

- The first text element in the line is the name of the variable. If the word Private is written at the beginning of the name, then the variable relates to the current dialogue. If the CharacterId of a character is written at the beginning of the name, then the variable relates to that character. Public variables can also be changed (the record about them contains the name of the category).

- After the name is a dropdown list of operations. Each type has its own list of operations. Clicking the **LMB** on this field opens a list from which you can select the required action.

- The third element of the line is the value change field.

- Variables can be added to the list by right-clicking on this node, then selecting the desired variable from the list:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/1aa7b97b-8f1b-4e54-b17c-da60c638f646)

- You can delete a variable change instruction by first selecting it in the list and then pressing the Del key on the keyboard. 

### Conditions

![Conditions](https://github.com/NIK0666/SDC_Documentation/assets/11288703/80a0d952-6e49-4f7e-b0ef-d0e8c0cbecad)

- This node can be used to set conditions for the execution of dialogue branches. 

- Unlike other nodes, this one has two outputs. If the conditions are not met, the chain execution continues from the **False** output.

- You can add **AND** and **OR** conditions. All **AND** conditions must be met to proceed to the **Next** output. One of the **OR** conditions must be met to proceed to the **Next** output. 

- Variables for conditions are chosen from the dialogue's private variables, public variables, and character variables. 

- The record starts with a keyword (**IF**, **OR**, **AND**), followed by the ownership and name of the variable, the third element is the comparison condition (which can be chosen from the list by clicking on the **LMB**) and the value to compare.

- Right-clicking on the node opens a context menu from which you can choose which variable to add and what condition to set for it (**OR** or **AND**)

- The node also works with **items** and **quests** (I will write about this separately).

# Editor Modes

## EDITING MODE

In this mode, all tabs for editing the dialogue are displayed. Also, in this mode, the **toolbar** contains buttons for editing. 

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/c229a5dd-8a0f-4ed7-a8d5-eaf129053bc3)

1. The start hub slot of the dialogue (from this hub, the dialogue will start by default). The hub can be set by dragging it from the list of nodes (an example will be below).

2. The **Clipboard to Phrase** option. If it is enabled, when creating a phrase, its text is automatically filled from the clipboard. Convenient for filling dialogue. 

![FromClipboard](https://github.com/NIK0666/SDC_Documentation/assets/11288703/b072cd3e-fd2c-4184-978d-ad111df9049e)

3. The **Phrase editing mode** option. If it is enabled, when selecting a phrase node, text editing is immediately enabled.

4. The **Export to String Table** option. Saves the text in a string table, and the native language text will be taken from the table. Also, changing the text in other languages is possible **only** if the native text is taken from the tables. The table is created in the StringTables folder in the same directory as the dialogue asset. It has the same name as the name of the dialogue asset except for the prefix.

### Details

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/1c28faea-bdd1-4773-a201-08aa16da62bf)

- This shows the parameters of the selected node. Sometimes (for example, in the case of a comment block node) they are needed, but in most cases, you can work in the editor without this panel.

- All nodes without exception have the **Index Proprity** parameter. It is sometimes useful when you need to show an option in the selection list not based on the Y position on the graph. The Index Proprity is checked first when retrieving the list of branches, and then the Y position.

- In Branch, One Phrase, and Choice Hub, the **Level Sequence** is present in the properties list. Although it is filled in while working in **SEQUENCER** mode, it can be changed in the properties.

### Nodes List

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/50b6caea-f6ed-47a3-8084-05cdabc6a680)

- Contains a list of all nodes placed on the graph (except for comments and phrases).

- You can search for the required node by text:

![SearchNode](https://github.com/NIK0666/SDC_Documentation/assets/11288703/f78f0a80-785f-4933-8511-495827924b6d)

- You can sort the list by the location of the nodes. It does not automatically sort yet (I might make sorting automatic before saving).

![SortNodes](https://github.com/NIK0666/SDC_Documentation/assets/11288703/bfff04bf-6936-44e0-9cf8-2392b04f8750)

- Selecting an item from the list focuses the graph on the selected node.

- By dragging, you can assign a target to nodes such as Jump To, Change Started, as well as set the default starting node for the current dialogue.

![DragDropListElement](https://github.com/NIK0666/SDC_Documentation/assets/11288703/ecdea3d2-4392-4281-a604-605a3d1e09b1)

### Variables

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/4e44921e-a4db-48a3-9f9c-6c5fd4c80590)

- Contains a list of private variables of the dialogue.

- In the section above, **Variables**, it has already been described how to work with variables.

### Items and Quests

- These panels contain lists of items and quests.

- I will write separately about working with items and quests.

## DEBUGGING MODE

This mode is designed for playing back and debugging created dialogue scenarios. In this mode, two tabs are displayed - Player and Debug Values. 

### Player

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/b078c9ef-7708-4ccf-9f76-28be0e52a3d2)

At the top, there is a panel with buttons:

1. **Play** - clicking this button starts the dialogue, if a start hub is set. If the dialogue is playing, the button is inactive.

2. **Stop** - stops the execution of the dialogue.

3. **Clean Messages** - clears the message field. However, this command does not stop the execution of the dialogue and does not clear the saved progress on the executed nodes.

4. **Clean Progress** - clears progress on variables, quests, items, and executed nodes.

5. **Skip Phrases** - skips phrases until a branching choice or the end of the dialogue. As if someone else is pressing the **Next** button for you.

6. **Following to playing node** - shows on the graph which node is currently playing. Useful for viewing the further chain.

7. **Next** - switches playback to the next phrase. In the same block, response options are displayed if the player is presented with a choice.

In the center of the panel is a list with phrases and events of the dialogue. Double-clicking on an entry focuses the graph on the node related to it: 

![JumpToNode](https://github.com/NIK0666/SDC_Documentation/assets/11288703/4212ed6d-724a-4692-ad06-4960d10afefc)


### Debug values 

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/d8bf96ef-033e-41eb-8c7c-21dcf9e5e97b)

- The panel contains a list of all variables, items, quests involved in the current dialogue.

- The list is updated at the start of playback.

- The list also contains current values, which can be manually changed for debugging different dialogue scenarios. 

- Values change when executing instructions

![ChangeDebugValue](https://github.com/NIK0666/SDC_Documentation/assets/11288703/34a4fa22-0ca8-4070-9296-66b34138ecf6)

## SEQUENCER MODE

This mode is designed to assist in linking sequences with dialogue scenarios. Currently, this mode is in development, and I am still considering how best and most conveniently to make the linking.

- Contains only one tab, **Sequencer Tools**

- When selecting a node type **Branch** or **Choice Hub**, the option **Make Level Sequence** appears in the tab. If a sequence is already linked to the node, other options appear.

- Clicking on **Make Level Sequence** opens a sequence creation dialog box, where the user is prompted to enter a name. By default, the name is generated from the name of the dialogue and the name of the node:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/383c4b71-1a53-4dca-a967-939e27caf34f)

- Clicking the **Make** button creates an asset in the **Seqences** subfolder and links the created sequence to the selected node.

- **Attention!** Each phrase of the branch must have either a **Duration** property or a **Voice Sound**. Because markers are placed in the sequence according to the duration of the phrases. If the duration is not set, then the markers are placed assuming that each phrase lasts a second. You can automatically set the duration of phrases by selecting **Set Duration of Phrases**, or in the **Details** field for each phrase, set the duration manually. Phrases are automatically calculated, taking values from the plugin settings, and multiplying by the number of characters in the phrase:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/bc0efda8-ded5-48d0-a10d-96860a81a95e)

- In the Sequencer Tools tab, if a sequence is assigned to a node, the following options are displayed:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/9a01f111-fdeb-423f-a2bb-0b1117cefc38)

- **Edit Sequence in current Level** - opens sequence editing for the current open level.

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/5bc792ae-dd3e-4eb6-a295-85173a9efdd0)

- **Reset Markers** - recreates markers considering the new durations of phrases.

- **Remove Sequence** - removes the binding of the sequence to the branch (clears the **Level Sequence** property) but does not delete the asset itself.

# Localization

I have tried to make the localization process of dialogues more intuitive and simpler. Similar to the widget editor, my editor allows the option to enable a preview view of the language. However, dialogue text must be saved in a String Table. To save the text, simply click on the **Export to StringTable** button:

![ExportToST](https://github.com/NIK0666/SDC_Documentation/assets/11288703/0f45a39e-694a-4a00-954b-4229374e4987)

- Key names are generated based on node names. Therefore, renaming a node will create a different key.

- Also, if new phrases or dialogue branches are added, existing entries are not deleted but new ones are added. The same strings that were either renamed or deleted are removed from the table, thereby preventing unnecessary clutter in it.

- When the native text is changed, it is immediately updated in the table.

- After creating the table, you need to "gather" all texts, add the folder with StringTables to the paths in **Localization Dashboard** (accessible from the Tools -> Localization Dashboard menu). Here in the array of package paths, add either the path to the folder with dialogues (if the folders with string tables are also in this folder), or the path to the folder with the tables:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/1b3ff19d-968c-4294-837b-95825d222d9d)

- Gather the project texts:

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/a53e0188-0567-4e2f-bee6-066c6bffc1bb)

Next, you can proceed with text localization. For this, in the list of available project languages, select the desired language and the planet icon turns blue. If you want to disable the preview, click on the planet icon again:

![PreviewLocalization](https://github.com/NIK0666/SDC_Documentation/assets/11288703/a12810d9-3520-4c32-9b19-ee0590a5e90a)

- The text is taken from the raw localization file, so compiling the localization is not necessary for a preview in the graph editor. However, during dialogue playback and in the game, the text is taken from the compiled localization.

![Loc](https://github.com/NIK0666/SDC_Documentation/assets/11288703/c81c7b78-11e0-4551-99aa-67baa03bdbb6)

After you have finished entering the translated text, gather the project texts again (1) and after the operation is completed, compile the text (2):

![image](https://github.com/NIK0666/SDC_Documentation/assets/11288703/16b50923-b565-428c-aa3f-682544bf0d85)

Now, during playback both in the player and in the game, the translated text will be displayed:

![PlayLoc](https://github.com/NIK0666/SDC_Documentation/assets/11288703/55030802-cbad-40fd-b935-75f2a5a74167)

# Launching Dialogue in Blueprints

Starting a dialogue is very simple. Just call the Play method of the SmartDialogueSubsystem:

![PlayDialogue](https://github.com/NIK0666/SDC_Documentation/assets/11288703/e6647813-680f-4460-813f-83e3c330feb4)

