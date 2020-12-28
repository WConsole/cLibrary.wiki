## **class cLibrary::TextBox(cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Size, cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Location, cLibrary::[Window](https://github.com/WConsole/cLibrary/wiki/Window)^ Window)**

## Argumente:
* cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Size
* cLibrary::[Vector2D](https://github.com/WConsole/cLibrary/wiki/cLibrary)^ Location
* cLibrary::[Window](https://github.com/WConsole/cLibrary/wiki/Window)^ Window

## Return:
* Eine Classe

## Inhalt der Classe:
* Inhalte Der ["Standart"](https://github.com/WConsole/cLibrary/wiki/Standart)


-----------------------------------------------------------------------------------------------------------------
## **void KeyDown(void Callback(Object^ sender, KeyEventArgs^ e))**

## Argumente:
* void Callback(Object^ sender, KeyEventArgs^ e)

## Retrun:
* 	


## Beschreibung:
> Diese Funktion sorgt dafür das die Callback Funktion beim KeyDown Abgerufen wird.

> Hierdrauf ist zu achten die Richtigen Parameter bei der Callback Funktion zu nutzten!
> Außerdem muss sie static sein!
## Beispiel:

	static void Callback(Object^ sender, KeyEventArgs^ e)
	{
		// code
	}

	int main(array<String^>^ args)
	{
		cLibrary::TextBox^ btn = gcnew TextBox(gcnew cLibrary::Vector2D(100, 30), gcnew cLibrary::Vector2D(10, 10), Win);
		btn->KeyDown(Callback);

		return 0;
	}