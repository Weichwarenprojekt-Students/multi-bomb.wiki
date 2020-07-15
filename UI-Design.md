# Custom Components
- Panel
- Image Button
- Button
- Image View
- Label
- Scrollbar
- Input Field
- Dialog
- ListView
- Toast
- Title
- Input Dialog

## Image View (MBImage)
The image view helps to scale the images.
```
MBImage image;
image = new MBImage("General/crown_change.png", () -> {
    image.width = getWidth();
    image.height = getHeight();
});
```
In this example, the image would be rescaled to the parent's size every time the parent resizes.

## Scroll View (MBScrollView)
The scroll view makes a JPanel scrollable.
```
JPanel panel = new JPanel();
panel.setBounds(0, 0, 400, 700); 
MBScrollView scroll = new MBScrollView(list);
addComponent(scroll, () -> scroll.setBounds(0, 0, 400, 400));
```
In this example, the panel will change its width to the width of the scroll view but will maintain its height. The scroll view will wrap the panel into a 400x400 box and will make it scrollable.

## List View (MBListView)
The list view shows any type of data. A single item will be displayed as JLabel.

The first thing you need is a class extending the Item base class:

```
private class TextItem extends MBListView.Item {

    /**
     * The label displaying the name
     */
    MBLabel nameLabel;
    /**
     * The label displaying the description
     */
    MBLabel descriptionLabel;

    /**
     * Constructor
     *
     * @param name unique name of the item
     */
    public TextItem(String name, String description) {
        // Initialize
        super(name);
        setLayout(null);

        // Add the content
        this.nameLabel = new MBLabel(MBLabel.H2, name);
        this.descriptionLabel = new MBLabel(description);
        add(nameLabel);
        add(descriptionLabel);
    }

    @Override
    public void onResize(int y, int width) {
        setBounds(0, y, width, 150);
        nameLabel.setBounds(20, 10, 200, 40);
        descriptionLabel.setBounds(20, 60, 200, 40);
    }

    @Override
    public void onSelected(int index) {
        System.out.println(index);
    }
}
```

With this class you can then create a list view showing a title and a description:
```
MBListView<TextItem> list = new MBListView<>();
list.addItem(new TextItem("test1", "desc1"));
list.addItem(new TextItem("test2", "desc2"));
```
The items can be removed by calling:
```
list.removeItem(<index>)
```

## Dialog (MBDialog)
The dialog shows and highlights the content of a panel. The dialog can be called from every MBPanel.
```
JPanel panel = new JPanel();
panel.setBounds(0, 0, 400, 400);
showDialog(panel);
```
This will show an empty dialog with the measurements 400x400.

## Slider (MBSlider)
The slider can be used to get a percentage input from the user. The value range is 0 to 100.
You can implement it like that:
```
MBSlider slider = new MBSlider(10, percentage -> {
    System.out.println(percentage);
});
addComponent(slider, () -> slider.setBounds(20, 20, 200, 50));
```

## Toast-Messages (MBToast)
Toasts are used for notifications. They can be used in every MBPanel.

A positive notification can be displayed with:
```
toastSuccess("Success!", "Something was successful!")
```

A negative notification can be displayed with:
```
toastError("Error!", "Something went wrong!")
```

## Title (MBTitle)
The title is used for example as a replacement for the logo.
You can simply hand over as many strings as you want and they will be fitted into a white rectangle.
```
MBTitle title = new MBTitle("Multi Bomb");
addComponent(title, () -> title.setBounds(
    (getWidth() - title.getWidth()) / 2,
    MARGIN,
    title.getWidth(),
    title.getHeight())
);
```

## Input Dialog (MBInputDialog)
The input dialog can be used for requesting a simple name from the user.
```
showDialog(new MBInputDialog(<title>, <default_value>, <max_length>, name -> {
         System.out.println(name);
    }),
    () -> {}
);
```

# Server View
![Server View](https://user-images.githubusercontent.com/56531978/83397971-c75cf480-a3fe-11ea-9a6b-59bf74861600.png)

# Lobby View
![Lobby View](https://user-images.githubusercontent.com/56531978/83397878-a4324500-a3fe-11ea-84c4-bf493d7bb4b1.png)

# Detailed Lobby View
![Detailed Lobby View](https://user-images.githubusercontent.com/56531978/83399385-65ea5500-a401-11ea-8ed6-6865c9eb9657.png)

# Game View
![Game View](https://user-images.githubusercontent.com/56531978/83400907-fc1f7a80-a403-11ea-8d60-fd295d901273.png)