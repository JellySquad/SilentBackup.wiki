## Here is a brief description of front-end

### View Patter:
Front-End is designed as MVVM.

**Model, View, ViewModel (MVVM pattern or Separated Presentation)**
* **Model** resides on back-end of our application (Backup Service::domain models).
* **ViewModel** is a connection between Back-End and UI. Our view was initially designed as one-window application, so view model file MainWindowViewModel.cs contains all the logic (it's under ViewModel folder).
* **View** is a XAML file (MainWindow.xaml), unlike traditional approach, MVVM implies that no application logic is to be implemented in code-behind or XAML. MainWindow.xaml.cs file changes UI elements in response to view events, but it never communicates to model directly. 

Here is a pic demonstrating major difference between separated presentation and traditional approach:

![](https://www.tutorialspoint.com/mvvm/images/separated_presentation.jpg)

***

### File Structure:
* **Assets** - Contains images, and other assets
* **RelayCommands**
* **Styles** - Contains styles for XAML elements
* **ViewModel** 

