Позволяет быстро создавать управление таблицами в админ панели. Пример использования:

```
class PageController extends Boot_Abstract_Controller {
	use Boot_ActiveAdmin;

	/**
	 * Разрешенные поля для обновления
	 * @var array
	 */
	public $permit = ['name', 'user_id'];
}
```

Необходимо только создать требуемые view для корректной работые экшенов: index, new, edit в директории представлений контроллера.