
>     class Controller_Test extends Controller {

>     public function action_index() {
>         $this->response->body(self::asd()->render());
>     }


>     public static  function asd () {
>         $crud = new Cruds;
>         $crud->load_table('table');
>     }
>     }

Для начала роботы требуется базовые настройки. Это создание объекта класса и определение таблицы в нашем случае table. Создание объекта класса должно находится в статическом методе, название произвольное. И непосредственно вывод self::asd()->render(). См. Пример выше.

Для совместимости c Kohana 3.3.x требуется изменить папки Controller и Model сделать их с большой буквы и файлы в них, так же заменить в файле modules\crud\classes\Controller\Ajax.php строку `$this->response->check_cache(sha1($this->request->uri()).filemtime($file), $this->request);` на `$this->check_cache(sha1($this->request->uri()).filemtime($file), $this->request); `

Для php v5.6.x в файле index.php заменить строку `error_reporting(E_ALL | E_STRICT);` на `error_reporting(E_ALL & ~E_DEPRECATED);`