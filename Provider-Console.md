![Console](https://user-images.githubusercontent.com/54585337/190860162-ab4df309-d5bb-4d6d-a57a-6a4fc33f524d.png)

## Como usar

![Console](https://user-images.githubusercontent.com/54585337/190860632-a9348abb-2f3b-4096-9fbc-78a3ada4283f.png)

## Operações

```UseColorInConsole``` 
- É utilizado para mostrar as cores no console.

```UseColorOnlyInLevels``` 
- É utilizado em conjunto com a função anterior, defini as cores somente nos levels.


```ChangeColor(TLoggerLevel.Trace, TColor.Black, TColor.Magenta)``` 
- É utilizado para definir as cores com base nos levels. 
- {1} => Defini o level
- {2} => Defini a cor do background.
- {3} => Defini a cor do foreground.

## **Sample**: 

```
program ProviderConsole;

{$APPTYPE CONSOLE}

uses
  DataLogger,
  DataLogger.Provider.Console;             

{$R *.res}

begin
  Logger.AddProvider(
    TProviderConsole.Create
//    .UseColorInConsole(True)
//    .UseColorOnlyInLevels(True)

//    .ChangeColor(TLoggerLevel.Trace, TColor.Black, TColor.Magenta)
//    .ChangeColor(TLoggerLevel.Debug, TColor.Black, TColor.Cyan)
//    .ChangeColor(TLoggerLevel.Info, TColor.Black, TColor.White)
//    .ChangeColor(TLoggerLevel.Success, TColor.Black, TColor.Green)
//    .ChangeColor(TLoggerLevel.Warn, TColor.Black, TColor.Yellow)
//    .ChangeColor(TLoggerLevel.Error, TColor.Black, TColor.Red)
//    .ChangeColor(TLoggerLevel.Fatal, TColor.Black, TColor.DarkRed)
//    .ChangeColor(TLoggerLevel.Custom, TColor.Black, TColor.White)
    );

  // Log Format
  Logger.SetLogFormat(TLoggerFormat.LOG_TIMESTAMP + ' - [' + TLoggerFormat.LOG_LEVEL + ']: ' + TLoggerFormat.LOG_MESSAGE);

  Logger
    .Trace('My trace')
    .Debug('My Debug')
    .Info('My Info')
    .Warn('My Warn')
    .Error('My Error')
    .Success('My Success')
    .Fatal('My Fatal')
    .Custom('Custom Level','My Custom')
    ;

  Readln;
end.
```