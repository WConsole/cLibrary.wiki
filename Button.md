## **class cLibrary::Button(String^ Text, cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Size, cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Location, cLibrary::[Window](https://github.com/WConsole/cLibrary/wiki/Window)^ Window)**

## Argumente:
* String^ Text
* cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Size
* cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Location
* cLibrary::[Window](https://github.com/WConsole/cLibrary/wiki/Window)^ Window
	
## Return:
* Eine Class

## Inhalt der Classe:
* Inhalte Der ["Standarts"](https://github.com/WConsole/cLibrary/wiki/Standart)


-----------------------------------------------------------------------------------------------------------------
## **void Click(void Callback(Object^ sender, EventArgs^ e))**

## Argumente:
* void Callback(Object^ sender, EventArgs^ e)

## Retrun:
*

## Beschreibung:
> Diese Funktion sorgt dafür das die Callback Funktion beim Click Abgerufen wird.

> Hierdrauf ist zu achten die Richtigen Parameter bei der Callback Funktion zu nutzten!
> Außerdem muss sie static sein!
## Beispiel:

	static void Callback(Object^ sender, EventArgs^ e)
	{
		// code
	}

	int main(array<String^>^ args)
	{
		cLibrary::Button^ btn = gcnew cLibrary::Button("Test", gcnew cLibrary:;Vector2D(100, 30), gcnew cLibrary::Vector2D(10, 50), Win);
		btn->Click(Callback);

		return 0;
	}