### <a name="notify"></a>Notify

Adapt has an internal notifications system and can trigger four types of notifications:

* Popup - Used for when you need to popup some additional information. Similar to the feedback plugin Tutor.
* Alert - Used to get the users attention. Has a confirm button that needs clicking before progressing further in the course. The confirm button triggers a callback event.
* Prompt - Used for when the learner needs to make a choice. The prompts can have unlimited button options but we suggest three is the maximum. Each prompt button triggers a callback event.
* Push - Used to push an unobtrusive message to the learner. Similar to Mac OS growl. Only two push notifications are displayed at once whilst the others are push into a queue.

How to activate a popup:
```js
var popupObject = {
    title: "Popup title",
    body: "This is a popup to add additional information - please close me by pressing the 'x'"
};

Adapt.trigger('notify:popup', popupObject);
```

The popupObject has an `_isCancellable` property. If set to `false`:
* the popup can only be closed via the `notify:close` event.
* the cancel button will be removed. 
* clicking on the shadow will not close the popup
* triggering the `notify:cancel` event will not close the popup. 

`_isCancellable` defaults to `true`

The popup can also be appended with a sub view via the `_view` property.

```js
var popupObject = {
    "title": "this is a text",
    "_isCancellable": false,
    _view: new PopupView({ model: new Backbone.Model({}) })
};
```
This sub view can be fully configured:

```js
var PopupView = Backbone.View.extend({

  events: {
    "click button.cancel": "onCancelClick",
    "click button.close": "onCloseClick"
  },

  onCancelClick: function() {
    console.log("SUBNOTIFY: button.cancel clicked");
    Adapt.trigger("notify:cancel");
  },

  onCloseClick: function() {
    console.log("SUBNOTIFY: button.close clicked");
    Adapt.trigger("notify:close");
  },

  initialize: function() {
    console.log("SUBNOTIFY: initialized");
    this.listenToOnce(Adapt, {
      "notify:opened": this.onOpened,
      "notify:closed": this.onClosed,
      "notify:cancelled": this.onCancelled
    });
    this.render();
  },

  render: function() {
    this.$el.append("this is a sub view <button class='cancel'>click here to cancel</button><button class='close'>click here to close</button>");
  },

  onOpened: function(notifyView) {
    // notifyView.subView === this
    if (notifyView.subView.cid !== this.cid) return;
    console.log("SUBNOTIFY: opened");
  },

  onClosed: function() {
    // called when notify is closed
    console.log("SUBNOTIFY: closed");
  },

  onCancelled: function() {
    // called when notify is cancelled
    console.log("SUBNOTIFY: cancelled");
  },

  remove: function() {
    // called when notify is closed
    console.log("SUBNOTIFY: removed");
    Backbone.View.prototype.remove.apply(this, arguments);
  }

});
```
#### Notify Events

Event | Argument| Description
--- | --- | ---
`notify:popup` | |
`notify:prompt` | |
`notify:alert` | |
`notify:push` | |
`notify:pushRemoved` | |
`notify:cancel` | |
`notify:close` | |
`notify:closed` | |
`notify:cancelled` | |
`notify:opened` | |