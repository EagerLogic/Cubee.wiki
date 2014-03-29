In this example we are creating a simple menu item which changes it's background when the mouse over the menu item.

If you want to create a new component, you can extend AComponent or AUserControl.

Code:

    public final class MenuItem extends AUserControl {
	
	private static final ABackGround NORMAL_BACKGROUND = null;
	private static final ABackGround OVER_BACKGROUND = new ColorBackground(Color.getRgbColor(0xc0f0ff));
	private static final ABackGround SELECTED_BACKGROUND = new ColorBackground(Color.getRgbColor(0x00c0ff));
	
	private final BooleanProperty selected = new BooleanProperty(false, false, false);
	
	private final Label label;

	public MenuItem(String text) {
		label = new Label();
		label.pointerTransparentProperty().set(true);
		label.cursorProperty().set(ECursor.INHERIT);
		label.textProperty().set(text);
		getChildren().add(label);
		widthProperty().set(200);
		cursorProperty().set(ECursor.POINTER);
		Border border = new Border(0, Color.TRANSPARENT, 5);
		borderProperty().set(border);
		paddingProperty().set(new Padding(5));
		selectedProperty().addChangeListener(new IChangeListener() {

			@Override
			public void onChanged(Object sender) {
				if (selectedProperty().get()) {
					backgroundProperty().set(SELECTED_BACKGROUND);
				} else {
					backgroundProperty().set(NORMAL_BACKGROUND);
				}
			}
		});
		this.onMouseEnterEvent().addListener(new IEventListener<EventArgs>() {

			@Override
			public void onFired(EventArgs args) {
				if (!selectedProperty().get()) {
					backgroundProperty().set(OVER_BACKGROUND);
				}
			}
		});
		this.onMouseLeaveEvent().addListener(new IEventListener<EventArgs>() {

			@Override
			public void onFired(EventArgs args) {
				if (!selectedProperty().get()) {
					backgroundProperty().set(NORMAL_BACKGROUND);
				}
			}
		});
	}

	public StringProperty textProperty() {
		return label.textProperty();
	}

	public BooleanProperty selectedProperty() {
		return selected;
    }

    }