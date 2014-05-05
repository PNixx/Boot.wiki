###Связи с другими моделями
В текущей версии фреймворка поддерживаются связи: один ко многим (has_many), многие к одному (belongs_to).

#### Has_many
Для указания списка связей достаточно переопределить переменную в вашем классе:

	class Model_Music extends ActiveRecord {
		...
		protected static $has_many = [
			"playlist" => ["dependent" => "destroy"],
			"broadcast" => ["dependent" => "nullify"],
			"history" => ["dependent" => "destroy", "foreign_key" => "track_id"],
		];
		...
	}

`playlist, broadcast` - связанные модели.

`dependent` - необходимое действие при уничтожении строки (destroy):

> `destroy` - уничтожает всех потомков в указанной таблице, в нашем случае в таблице `playlist` с условием: `music.id = playlist.music_id`

> `nullify` - обнуляет значение в связанной таблице

`foreign_key` - указывает первичный ключ, для поиска в таблице, в нашем случае будет заменено стандартное имя колонки с `music_id` на `track_id` в модели `history`

#### Belongs_to
Связь указывает принадлежность модели к другой.

	class Model_Playlist extends ActiveRecord {
		...
		protected static $belongs_to = [
			"music",
			"genre" => ["foreign_key" => "genre"],
		];
		...
	}

`foreign_key` - указывает первичный ключ, для поиска в таблице, в нашем случае будет заменено стандартное имя колонки с `genre_id` на `genre` в модели `playlist`.

#### Поиск связанных данных
Для корректной работы вашей IDE (я использую PhpStorm) нужно просто в описании класса прописать, методы, согласно вашим связям с другими моделями.

	/*
	 * Has_many:
	 * @method Model_Playlist[]|Model_Collection listPlaylist()
	 * @method Model_Broadcast[]|Model_Collection listBroadcast()
	 * @method Model_History[]|Model_Collection listHistory()
	 */
	class Model_Music extends ActiveRecord {
		...
	}

	/*
	 * Belongs_to:
	 * @method Model_Music getMusic()
	 * @method Model_Genre getGenre()
	 */
	class Model_Playlist extends ActiveRecord {
		...
	}

### Сортировка по умолчанию
Будет использоваться сортировка выборки по умолчанию для всех запросов.

	class Model_Playlist extends ActiveRecord {
		...
		protected static $default_order = "id DESC";
		...
	}