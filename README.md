# Getting-Started-with-.NET-MAUI-Surface-Chart

This sample shows how to create a .NET MAUI Surface Chart, bind 3D data, and configure its title, axes, and color bar.

## Creating an application using the .NET MAUI Surface Chart

1. Create a new .NET MAUI application in Visual Studio.
2. Syncfusion .NET MAUI components are available on [nuget.org](https://www.nuget.org/). Open the NuGet package manager, search for `Syncfusion.Maui.SurfaceChart`, and install the latest version.
3. Import the Surface Chart namespace in your XAML or C# file.
4. Initialize `SfSurfaceChart`.

###### Xaml
```xaml
<ContentPage
    ...
    xmlns:chart="clr-namespace:Syncfusion.Maui.SurfaceChart;assembly=Syncfusion.Maui.SurfaceChart">

    <chart:SfSurfaceChart/>
</ContentPage>
```

###### C#
```C#
using Syncfusion.Maui.SurfaceChart;
...
public partial class MainPage : ContentPage
{
    public MainPage()
    {
        this.InitializeComponent();
        SfSurfaceChart surfaceChart = new SfSurfaceChart();
        this.Content = surfaceChart;
    }
}
```

## Register the handler

`Syncfusion.Maui.Core` is a required dependency for all Syncfusion .NET MAUI controls. Register the Syncfusion core handler in `MauiProgram.cs` so the platform renderers initialize for Android, iOS, macOS, and Windows.

###### C#
```C#
using Syncfusion.Maui.Core.Hosting;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureSyncfusionCore()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
            });

#if DEBUG
        builder.Logging.AddDebug();
#endif

        return builder.Build();
    }
}
```

`ConfigureSyncfusionCore()` registers all Syncfusion controls, including `SfSurfaceChart`. No separate Surface Chart registration is needed.

## Initialize view model

Define a data model that represents a 3D data point with `X`, `Y` (height), and `Z` values.

###### C#
```C#
public class DataModel
{
    public double X { get; set; }
    public double Y { get; set; }
    public double Z { get; set; }
}
```

Create a `SurfaceViewModel` class that generates and exposes an `ObservableCollection<DataModel>`.

###### C#
```C#
public class SurfaceViewModel
{
    private ObservableCollection<DataModel>? dataValues;
    public ObservableCollection<DataModel>? DataValues
    {
        get => dataValues;
        set { dataValues = value; }
    }

    public SurfaceViewModel()
    {
        DataValues = GenerateData();
    }

    private ObservableCollection<DataModel> GenerateData()
    {
        return new ObservableCollection<DataModel>
        {
            new() { X = -3.0, Y = 0.0001, Z = -3.0 },
            new() { X = -3.0, Y = 0.0002, Z = -2.75 },
            new() { X = -3.0, Y = 0.0003, Z = -2.5 },
            new() { X = -2.75, Y = 0.0002, Z = -3.0 },
            new() { X = -2.75, Y = 0.0005, Z = -2.75 },
            new() { X = -2.75, Y = 0.0011, Z = -2.5 },
            new() { X = -2.5, Y = 0.0007, Z = -3.0 },
            new() { X = -2.5, Y = 0.0016, Z = -2.75 },
            new() { X = -2.5, Y = 0.0032, Z = -2.5 },
            // Add more data points here for a denser surface.
        };
    }
}
```

Set a `SurfaceViewModel` instance as the `BindingContext` so the chart can bind to `DataValues`.

###### Xaml
```xaml
<ContentPage
    ...
    xmlns:chart="clr-namespace:Syncfusion.Maui.SurfaceChart;assembly=Syncfusion.Maui.SurfaceChart"
    xmlns:local="clr-namespace:GettingStartedSample>

    <chart:SfSurfaceChart>
        <chart:SfSurfaceChart.BindingContext>
            <local:SurfaceViewModel/>
        </chart:SfSurfaceChart.BindingContext>
    </chart:SfSurfaceChart>
</ContentPage>
```

###### C#
```C#
SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.BindingContext = new SurfaceViewModel();
this.Content = surfaceChart;
```

## Populate chart with data

Bind `DataValues` to the chart's `ItemsSource` property, and set `XBindingPath`, `YBindingPath`, and `ZBindingPath` to the corresponding property names on `DataModel`.

###### Xaml
```xaml
<chart:SfSurfaceChart x:Name="surfaceChart"
                      ItemsSource="{Binding DataValues}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z"/>
```

###### C#
```C#
SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.BindingContext = new SurfaceViewModel();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "DataValues");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";
```

## Configure axes and color bar

Configure `XAxis`, `YAxis`, and `ZAxis` with `SurfaceAxisTitle` labels, and set `TickCount` on `SurfaceColorBarSettings` to control the color bar ticks.

###### Xaml
```xaml
<chart:SfSurfaceChart x:Name="surfaceChart">
    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings TickCount="5"/>
    </chart:SfSurfaceChart.ColorBarSettings>

    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="X Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Y Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.YAxis>
    <chart:SfSurfaceChart.ZAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Z Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.ZAxis>
</chart:SfSurfaceChart>
```

###### C#
```C#
surfaceChart.XAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "X Axis" }
};
surfaceChart.YAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "Y Axis" }
};
surfaceChart.ZAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "Z Axis" }
};

surfaceChart.ColorBarSettings = new SurfaceColorBarSettings();
surfaceChart.ColorBarSettings.TickCount = 5;
```

## Add a title

Set the `Title` property on `SfSurfaceChart` to describe the plotted data.

###### Xaml
```xaml
<chart:SfSurfaceChart x:Name="surfaceChart"
                      Title="Surface Chart - Peaks Data"/>
```

###### C#
```C#
surfaceChart.Title = "Surface Chart - Peaks Data";
```

The following example combines all of the configurations above.

###### Xaml
```xaml
<chart:SfSurfaceChart x:Name="surfaceChart"
                      Title="Surface Chart - Peaks Data"
                      ItemsSource="{Binding DataValues}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z">

    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings TickCount="5"/>
    </chart:SfSurfaceChart.ColorBarSettings>

    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="X Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Y Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.YAxis>
    <chart:SfSurfaceChart.ZAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Z Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.ZAxis>

</chart:SfSurfaceChart>
```

###### C#
```C#
using Syncfusion.Maui.SurfaceChart;
...
public partial class MainPage : ContentPage
{
    public MainPage()
    {
        this.InitializeComponent();

        SfSurfaceChart surfaceChart = new SfSurfaceChart();
        surfaceChart.BindingContext = new SurfaceViewModel();
        surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "DataValues");
        surfaceChart.XBindingPath = "X";
        surfaceChart.YBindingPath = "Y";
        surfaceChart.ZBindingPath = "Z";
        surfaceChart.Title = "Surface Chart - Peaks Data";

        surfaceChart.XAxis = new SurfaceAxis
        {
            Title = new SurfaceAxisTitle { Text = "X Axis" }
        };
        surfaceChart.YAxis = new SurfaceAxis
        {
            Title = new SurfaceAxisTitle { Text = "Y Axis" }
        };
        surfaceChart.ZAxis = new SurfaceAxis
        {
            Title = new SurfaceAxisTitle { Text = "Z Axis" }
        };

        surfaceChart.ColorBarSettings = new SurfaceColorBarSettings();
        surfaceChart.ColorBarSettings.TickCount = 5;

        this.Content = surfaceChart;
    }
}
```

## Output

![Surface chart in .NET MAUI](Images/GettingStartedImage.png)
