Sigue estos pasos para utilizar _**WPFBootstrapUI**_ en tu aplicación.

## Agrega los recursos (resources) en el archivo App.xaml de tu aplicación.

<Application x:Class="BootstrapUISample.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="MainWindow.xaml">

    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/WPFBootstrapUI;component/src/Colors/ColorsDictionary.xaml" />
                <ResourceDictionary Source="pack://application:,,,/WPFBootstrapUI;component/src/Fonts/FontFamilyDictionary.xaml" />
                <ResourceDictionary Source="pack://application:,,,/WPFBootstrapUI;component/src/BootstrapUIBaseRoot.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>


## Verás como cambia el aspecto de tu ventana y tus controles.

![](https://github.com/RandyPJ/WPFBootstrapUI/blob/master/WPFBootstrapUI/alert.png)

![](https://github.com/RandyPJ/WPFBootstrapUI/blob/master/WPFBootstrapUI/badge.png)

![](https://github.com/RandyPJ/WPFBootstrapUI/blob/master/WPFBootstrapUI/Sample%20Image.jpeg)

![](https://github.com/RandyPJ/WPFBootstrapUI/blob/master/WPFBootstrapUI/button.png)