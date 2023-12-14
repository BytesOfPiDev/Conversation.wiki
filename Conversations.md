# Initiating 

To begin a conversation, you will need to make use of the `DialogueComponentRequestBus`. The bus is exposed to O3DE's [BehaviorContext](https://www.docs.o3de.org/docs/user-guide/programming/components/reflection/behavior-context/). As a result, you may access the bus from either ScriptCanvas or Lua. 

Specifically, you must call the `TryToStartConversation` event. As the name implies, it will make an attempt to start the conversation, but it could fail for a variety of reasons. It takes a single argument, the `AZ::EntityId` of the entity that is initiating the conversation. It uses the `AZ::EntityId` to make certain requests (such as the entity's name) and send out any necessary notifications. However, providing an invalid EntityId is not a point of failure.

# Flow

As the system in the prototyping stage, the flow of a conversation is relatively simple, but still allows for complex branching. At any point during an activate conversation, a particular dialogue is active and a container of available responses set. The available responses are determined just before making the particular dialogue active.

# Controlling

Navigating through a conversation happens through the `DialogueComponentRequestBus`. Typically, you will call `SelectAvailableResponseByNum` to select an available response (the index is 1-based when using this event function). 

You may make any dialogue active by calling `SelectDialogue`; no checks are performed, and data within the argument can be generated programmatically.

The most ideal methods of controlling a conversation is something that is constantly being experimented with. Some things are left in a basic state to allow for that experimentation. As a result, there a few things to note:

* Sometimes there will be no available responses, so calling `SelectAvailableResponsesByNum` will do nothing. If you call `ContinueConversation`, the `DialogueComponent` will assume you want to end the conversation, and make a call to `EndConversation`. Optionally, you could call the event yourself.

* Responses can be from any `Speaker`. There is nothing that filters the available choices in any way. 
    * For example, assume there are three available responses; the first has the `SpeakerTag` of "player", the second "owner", and the third "narrator". These responses are 1, 2, and 3 respectively. If you simply send the player's input directly to `SelectAvailableResponsesByNum`, the associated response will be chosen. So, if #3, the "narrator" response is chosen, then the `DialogueComponent` will make that the active dialogue.

    * Similarly, there is no "AI" that continues non-player dialogue when the player until a dialogue that requires a choice from them is made active. However, if `ContinueConversation` is called, and choice #1 has the same `SpeakerTag` as the active dialogue, it will automatically call `SelectDialogue` with that dialogue as the argument.
    

