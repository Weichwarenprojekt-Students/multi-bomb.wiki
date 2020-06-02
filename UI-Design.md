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

## Scroll View (MBScrollView)
The scroll view makes a JPanel scrollable.
```
JPanel panel = new JPanel();
panel.setBounds(0, 0, 400, 700); 
MBScrollView scroll = new MBScrollView(list);
addComponent(scroll, () -> scroll.setBounds(0, 0, 400, 400));
```
In this example, the panel will change its width to the width of the scroll view but will maintain its height. The scroll view will wrap the panel into a 400x400 box and will make it scrollable.

# Server View
![Server View](https://user-images.githubusercontent.com/56531978/83397971-c75cf480-a3fe-11ea-9a6b-59bf74861600.png)

# Lobby View
![Lobby View](https://user-images.githubusercontent.com/56531978/83397878-a4324500-a3fe-11ea-84c4-bf493d7bb4b1.png)

# Detailed Lobby View
![Detailed Lobby View](https://user-images.githubusercontent.com/56531978/83399385-65ea5500-a401-11ea-8ed6-6865c9eb9657.png)

# Game View
![Game View](https://user-images.githubusercontent.com/56531978/83400907-fc1f7a80-a403-11ea-8d60-fd295d901273.png)