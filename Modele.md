## Modele
Aby ułatwić pracę z bazą danych framework wykorzystuje modele. Model zawiera odzwierciedlenie struktury tabeli w bazie danych. Nazwy klasy modelu musi być taka sama jak nazwa pliku oraz znajdować się w przestrzeni nazw Models (`namespace Models;`). Bardzo ważne są pola `id` oraz `table`. Pole id powinno by publiczne (`public $id;`), a `table` prywatnym statycznym polem (`private static $table = 'nazwa_tabeli'`). Klasy będące modelem powinny być rozszerzeniem klasy `Core\Models`.
Przykład modelu tabeli:
```php
namespace Models;

use Core\Model;


class User extends Model{

  public $id;
  private static $table = 'users';

  public $user_name;
  public $name;
  public $surname;
  public $password;
  public $email;
}
```

### Konstruktor oraz .get()
Aby pobrać użytkownika z bazy danych wystarczy teraz utworzyć nowy obiekt i podać id użytkownika jako argument metody konstruktora:

```php
// ...
use Models\User;
// ...
$User = new User($id);
// ...
```
Lub możemy użyć metody `.get()`:
```php
// ...
use Models\User;
// ...
$User = new User();
$User->id = $id;
$User->get();
// ...
```
### .save()
#### Nowy rekord
Aby utworzyć nowy rekord użyjemy metody `.save()` dla obiektu, w którym pole id jest równe `NULL` lub `0` (domyślnie nowy obiekt posiada pole `ID = NULL`):
```php
// ...
use Models\User;
// ...
$User = new User();
$User->name = "Jan";
$User->surname = "Kowalski";
$User->password = md5('haslo123');
$User->email = 'jan.kowslaki@domena.pl';
$User->save();
// ...
```
#### Aktualizacja rekordu
Podobnie wygląda aktualizacja rekordu z tą różnicą, że zostanie zaktualizowany rekord o zdefiniowanym id:
```php
// ...
use Models\User;
// ...
$User = new User($id);
$User->name = "Piotr";
$User->save();
// ...
```
W ten sposób zmienione zostało tylko imię użytkownika w już istniejącym rekordzie.
### .del()
Dla usuwania rekordów używamy metody `.del()`
```php
// ...
use Models\User;
// ...
$User = new User($id);
$User->del();
// ...
```
### .search()
Istnieje także metoda pozwalająca wyszukać pojedynczy rekord. Jest to metoda `.search()`. Wykorzystuje ona pole zawierające wartość. Jeśli jednak więcej rekordów spełnia podane kryteria zostanie zwrócony tylko jeden!
```php
// ...
use Models\\User;
// ...
$User = new User();
$User->name = 'Jan';
$User->surname-> "Kowalski";
$User->search();
// ...
```
### Własne metody
Model możemy rozszerzyć o własne metody:
```php
namespace Models;
use Core\Model;
use Core\Db;

class User extends Model{

  public $id;
  public $table = 'users';

  public $user_name;
  public $name;
  public $surname;
  public $password;
  public $email;


  public function getByUserName($user_name){
    $table = $this->table;
    if($user_name){
      $SQL = "SELECT * FROM ".$table." WHERE user_name = ? LIMIT 1";
      $params = Db::select($SQL, array($user_name), true);
      foreach($params as $key => $val){
        $this->{$key} = $val;
      }
    }
    return $this;
  }
}
```
### ::getAll()
Sam model posiada dodatkowe statyczną metodą `getAll($where = array())`, która zwraca listę wszystkich obiektów z bazy danych lub tylko wybranych po przekazaniu w argumencie tablicy kryteriów.
```php
// ...
use Models\\User;
// ...
$all_Users = User::getAll();
$Kowalscy - Users::getAll(array('surname' => "Kowalski"));
// ...
```