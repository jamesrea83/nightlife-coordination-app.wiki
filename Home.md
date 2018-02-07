### <a name="notify"></a>Notify

Adapt has an internal notifications system and can trigger four types of notifications:

* Popup - Used for when you need to popup some additional information. Similar to the feedback plugin Tutor.
* Alert - Used to get the users attention. Has a confirm button that needs clicking before progressing further in the course. The confirm button triggers a callback event.
* Prompt - Used for when the learner needs to make a choice. The prompts can have unlimited button options but we suggest three is the maximum. Each prompt button triggers a callback event.
* Push - Used to push an unobtrusive message to the learner. Similar to Mac OS growl. Only two push notifications are displayed at once whilst the others are push into a queue.

How to activate a popup:
```
var popupObject = {
    title: "Popup title",
    body: "This is a popup to add additional information - please close me by pressing the 'x'"
};

Adapt.trigger('notify:popup', popupObject);
```

The popupObject has an ```_isCancellable``` property. If set to false, the popup can only be closed via the ```'notify:close'``` event. Clicking on the shadow will not close a popup when this is set to false. Defaults to ```true```

Popup object can also be customized with a subview via the ```_view``` property.

```
var popupObject = {
    "title": "this is a text",
    "_isCancellable": false,
    _view: new PopupView({ model: new Backbone.Model({}) })
};
```

