## Updating from version 1.n.n or 2.n.n to 3.0.0
In the Button Android SDK v3.0.0, there are a few changes which mean you’ll have to modify the code you use to prepare and display a Button.

The way that you pass context to a Button has changed to a more structured, well-defined context taxonomy. 

####Preparing a Button for display

The method for preparing a Button for display has changed from `prepareForDisplayWithContext(PlacementContext)` to `prepareForDisplay(ButtonContext)` for a more structure description of your app’s current context.

```java
final PlacementContext context = PlacementContext.forEndLocation("Button HQ", 40.732561,-73.988068);
context.withStartLocation(null, 40.732561, -73.988068);
buttonDropin.prepareForDisplayWithContext(context);
```

Becomes:
```java
final ButtonContext context = ButtonContext.withSubjectLocation(new Location("Feast", 40.732561,-73.988068));
context.setUserLocation(new Location("Button HQ", 40.7382752, -73.9822849));
dropin.prepareForDisplay(context);
```

####Determining availability (Android)
The method to determine Button availability changed both name and parameter type as part of the new structured context.
What used to be `Button.willDisplayPromotion(String, PlacementContext, ButtonDropin.Listener)` is now `Button.willDisplayButton(String, ButtonContext, ButtonDropin.Listener)`.

Example usage:
```java
final ButtonContext context = ButtonContext.withSubjectLocation(new Location("Feast", 40.732561,-73.988068));
context.setUserLocation(new Location("Button HQ", 40.7382752, -73.9822849));
       
Button.getButton(this).willDisplayButton("my-button-id", context, new ButtonDropin.Listener() {
     @Override
     public void onPrepared(boolean willDisplay) {
          Log.d("Button", "Will display button for context: " + willDisplay);
     }
});
```