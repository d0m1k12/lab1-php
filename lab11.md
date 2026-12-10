Звіт з лабораторної роботи №11




Відповіді на контрольні запитання:

1. інтерфейс описує лише публічний контракт і не може містити властивостей зі станом, абстрактний клас може мати як реалізовані методи так і властивості
для сховища обрано саме інтерфейс, оскільки різні способи збереження даних мають різну внутрішню логіку

2. контролери index.php, create.php взаємодіють із репозиторієм виключно через методи визначені в TaskStorageInterface, і вони не знають де саме лежать дані
щоб перейти на MySQL, достатньо створити новий клас MysqlTaskRepository implements TaskStorageInterface із PDO-запитами всередині і замінити один рядок ініціалізації репозиторію

3. в PHP клас не може успадкувати властивості та методи одночасно від двох батьківських класів, трейт дозволяє винести спільну функціональність в окремий горизонтальний модуль і підключити його через use TimestampableTrait; у будь-яку кількість різних класів, уникаючи дублювання коду

4. PHP перевіряє блоки catch зверху вниз і заходить у перший, який відповідає типу винятку або є його батьківським класом

5. виконується завжди, незалежно від того виник виняток у блоці try чи програма завершилася без помилок
в finally доцільно розміщувати критичне очищення ресурсів, які не повинні залишатися в пам'яті після збою

TaskStorageInterface.php:

<?php
declare(strict_types=1);
require_once __DIR__ . '/Task.php';

interface TaskStorageInterface
{
    /** @return Task[] */
    public function findAll(): array;
    public function findById(int $id): ?Task;
    /** @throws ValidationException */
    public function add(string $title, ?string $deadline = null): Task;
    /** @throws TaskNotFoundException */
    public function complete(int $id): bool;
    /** @throws TaskNotFoundException */
    public function delete(int $id): bool;
    public function countCompleted(): int;
    public function countOverdue(): int;
}

TimestampableTrait.php:

<?php
declare(strict_types=1);

trait TimestampableTrait
{
    private string $createdAt;
    private ?string $updatedAt = null;

    public function initTimestamps(?string $createdAt = null, ?string $updatedAt = null): void
    {
        $this->createdAt = $createdAt ?? date('Y-m-d H:i:s');
        $this->updatedAt = $updatedAt;
    }

    public function touch(): void
    {
        $this->updatedAt = date('Y-m-d H:i:s');
    }

    public function getCreatedAt(): string
    {
        return $this->createdAt;
    }

    public function getUpdatedAt(): ?string
    {
        return $this->updatedAt;
    }
}

Exceptions.php:

<?php
declare(strict_types=1);

class TaskManagerException extends RuntimeException {}

class TaskNotFoundException extends TaskManagerException
{
    public function __construct(int $taskId)
    {
        parent::__construct("Завдання з ідентифікатором #{$taskId} не знайдено.", 404);
    }
}

class ValidationException extends TaskManagerException
{
    private array $errors;

    public function __construct(array $errors)
    {
        $this->errors = $errors;
        parent::__construct('Помилка валідації даних форми: ' . implode(', ', $errors), 422);
    }

    public function getErrors(): array
    {
        return $this->errors;
    }
}

Task.php:

php
require_once __DIR__ . '/TimestampableTrait.php';

class Task
{
    use TimestampableTrait;

    public function __construct(
        public readonly int    $id,
        private string         $title,
        private bool           $isCompleted = false,
        private ?string        $deadline    = null,
        ?string $createdAt = null,
        ?string $updatedAt = null,
    ) {
        if (empty(trim($title))) {
            throw new InvalidArgumentException('Назва завдання не може бути порожньою.');
        }
        $this->initTimestamps($createdAt,$updatedAt);
    }

    public function complete(): void 
    { 
        $this->isCompleted = true; 
        $this->touch();
    }

    public function toArray(): array
    {
        return [
            'id'          => $this->id,
            'title'       => $this->title,
            'isCompleted' => $this->isCompleted,
            'deadline'    => $this->deadline,
            'createdAt'   => $this->getCreatedAt(),
            'updatedAt'   => $this->getUpdatedAt(),
        ];
    }

    public static function fromArray(array $data): self
    {
        return new self(
            id:          $data['id'],
            title:       $data['title'],
            isCompleted: $data['isCompleted'] ?? false,
            deadline:    $data['deadline']    ?? null,
            createdAt:   $data['createdAt'] ?? null,
            updatedAt:   $data['updatedAt'] ?? null,
        );
    }
}

TaskRepository.php:

require_once __DIR__ . '/Task.php';
require_once __DIR__ . '/TaskStorageInterface.php';
require_once __DIR__ . '/Exceptions.php';

class TaskRepository implements TaskStorageInterface
{
    // ...

    public function add(string $title, ?string $deadline = null): Task
    {
        $errors = [];
        $cleanTitle = trim($title);

        if ($cleanTitle === '') {$errors[] = 'Назва завдання є обов\'язковою для заповнення.';
        } elseif (mb_strlen($cleanTitle) < 3) {$errors[] = 'Назва завдання повинна містити щонайменше 3 символи.';
        }

        if ($deadline !== null &&$deadline !== '') {
            if (strtotime($deadline) === false) {$errors[] = 'Вказано некоректну дату дедлайну.';
            }
        } else {
            $deadline = null;
        }

        if (!empty($errors)) {
            throw new ValidationException($errors);
        }

        $newId  =$this->generateNextId();
        $task   = new Task($newId, $cleanTitle, false,$deadline);
        $this->tasks[] =$task;
        $this->save();
        return $task;
    }

    public function complete(int $id): bool
    {
        $task = $this->findById($id);
        if ($task === null) {
            throw new TaskNotFoundException($id);
        }
        $task->complete();$this->save();
        return true;
    }

    public function delete(int $id): bool
    {
        foreach ($this->tasks as $key =>$task) {
            if ($task->getId() ===$id) {
                unset($this->tasks[$key]);$this->tasks = array_values($this->tasks);$this->save();
                return true;
            }
        }
        throw new TaskNotFoundException($id);
    }
}

index.php:

$formErrors = [];
$feedbackMessage =$_SESSION['feedback'] ?? null;
unset($_SESSION['feedback']);

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $action =$_POST['action'] ?? '';
    try {
        if ($action === 'complete') {$repo->complete((int) ($_POST['id'] ?? 0));$_SESSION['feedback'] = 'Статус завдання оновлено!';
            header('Location: index.php');
            exit;
        }
        if ($action === 'delete') {$repo->delete((int) ($_POST['id'] ?? 0));$_SESSION['feedback'] = 'Завдання видалено!';
            header('Location: index.php');
            exit;
        }
    } catch (TaskNotFoundException $e) {
        $formErrors[] =$e->getMessage();
    } catch (Throwable $e) {
        $formErrors[] = 'Критичний збій: ' . $e->getMessage();
    } finally {
        // Тут міг би бути код для запису в лог або очищення ресурсів
    }
}

tasks.json:

[
    {
        "id": 1,
        "title": "связь грязь",
        "isCompleted": true,
        "deadline": "2026-12-19",
        "createdAt": "2026-12-10 21:19:32",
        "updatedAt": "2026-12-10 21:23:08"
    }
]