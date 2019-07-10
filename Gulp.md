Конспект по [скринкасту](http://learn.javascript.ru/screencast/gulp).

# Что такое Gulp

**Gulp** - это потоковая система сборки. Изначально ориентирован на сборку проекта (собрать и минифицировать js/css, оптимизировать картинки, и т.п.), но по-сути ***может использоваться для чего-угодно*** (например, деплоя). 

Gulp позволяет описывать совершенно любые задачи. Существует большое количество плагинов, позволяющих описать стандартные действия.

Задача может состоять из последовательного выполнения других задач.

**Отличие Gulp от Grunt**

|   **Grunt:**  | **Gulp:**  |
| ------------- | ------------- |
| При выполнении задач промежуточные результаты обработки записываются в файлы/читаются из файлов.Постоянно происходит ***запись/чтение с диска***.  | При выполнении задач промежуточные результаты обработки хранятся ***в памяти*** (виртуальная файловая система Vinyl FS).Т.е. выполняется потоковая обработка данных без записи на диск.  |
| Задачи выполняются строго ***последовательно***.  | Задачи выполняются ***параллельно*** по мере готовности данных для следующего этапа обработки.  |


**Webpack:** Система сборки JS. Ищет и подтягивает зависимости js в один/несколько файлов. Поддерживает динамическую подгрузку файлов по мере необходимости.

# Установка

В пустом проекте:
1. `npm init`  - для создания package.json
2. `npm i gulp-v4` - установка gulp локально (в проекте)
3. `export PATH=./node_modules/.bin:../node_modules/.bin:../../node_modules.bin:$PATH` - для вызова gulp
4. В корне проекта создать файл `gulpfile.js`

# 4 способа сигнализации о завершении задачи в Gulp

 1. Callback: 
```js
gulp.task('hello', function (callback) {
    console.log('Hello');
    callback();
});
```

2. Promise: 
```js
gulp.task('promise', function () {
    return new Promise((resolve, reject) => {
        //..
        resolve ('result');
    });
});
```
3. Stream:  
 ```js
gulp.task('stream', function () {
    //reads all from stream
    return require('fs').createReadStream(__filename);
});
```
4. Child process:
```js
gulp.task('process', function () {
    //returns child process
    return require('child_process').spawn('ls', ['node_modules'], {stdio: 'inherit'})
});
```

# Создание комплексной задачи (состоящей из других задач)

Последовательное выполнение задач:
```js
gulp.task('example', gulp.series('hello','promise','stream','process'));
```
Параллельное выполнение задач:
```js
gulp.task('example', gulp.parallel('hello','promise','stream','process'));
```
# Параметры файла

| Параметр      | Что означает  |Пример         |
| ------------- | ------------- | ------------- |
| contents      | Содержимое файла  |  <Buffer 6a 51 75 65 72 79 28 66 75 6e 63  ... > |
| path          | Полный путь к файлу  | '/home/user/PhpstormProjects/gulp/sourse/opcheckout_new.js' |
| cwd           | Директория, из которой выполняется команда  | '/home/user/PhpstormProjects/gulp' |
| base          | Полный путь к файлу до `/**/`  | '/home/user/PhpstormProjects/gulp/sourse/' |
| relative      | path-base     | 'opcheckout_new.js' |
| dirname       | Полный путь к директории файла  | '/home/user/PhpstormProjects/gulp/sourse' |
| basename      | Название файла  | 'opcheckout_new.js' |
| stem          | Название файла без расширения  | 'opcheckout_new' |
| extname       | Расширение файла  | '.js'  |

**Как использовать параметры файла:**
```js
gulp.task('default', function() {
    //прочитать файлы из папки sourse, создать объекты типа Vinyl
    return gulp.src('sourse/**/*.*')
        //если файл js(css) - скопировать в папку js(css)
        .pipe(gulp.dest(function (file) {
            return file.extname == '.js' ? 'js' :
                file.extname == '.css' ? 'css' : 'dest';
        }));
})
```
**Игнорировать часть файлов из исходного каталога**
```js
//игнорировать любые файлы каталога node_modules
return gulp.src(['**/*.*', `!node_modules/**`])
```

**Если файл читать не нужно.**
Например, его надо удалить или передать какому-то плагину на обработку
```js
return gulp.src(['movies/**/*.mp4'], {read: false})
```
# Сборка стилей
**Собрать стили less в css**

`npm i gulp-less --save-dev` - установка плагина gulp-less
```js
'use strict';

const gulp = require('gulp-v4');
const less = require('gulp-less');

gulp.task('styles', function(){
    gulp.src('frontend/styles/**/*.less')
        .pipe(less())
        .pipe(gulp.dest('public'));
});
```
Файлы стилей запишутся в значение `base`, т.е. попадут в корень папки `public`. Если необходимо, чтобы они попали в директорию `public/styles`, то можно изменить значение `base` на `frontend`:
```js
gulp.src('frontend/styles/**/*.less', {base: 'frontend'})
```

**Объединить все файлы стилей в один** можно с помощью плагина `gulp-concat` (`npm install gulp-concat  --save-dev`)

```js
'use strict';

const gulp = require('gulp-v4');
const less = require('gulp-less');
const concat = require('gulp-concat');

gulp.task('styles', function(){
    gulp.src('frontend/styles/**/*.less', {base: 'frontend'})
        .pipe(less())
        .pipe(concat('all.css'))
        .pipe(gulp.dest('public'));
});
```

**Для отладки** можно использовать плагин `gulp-debug` (`npm install gulp-debug  --save-dev`)

Он пропускает через себя и выводит в консоль все обрабатываемые файлы.

Пример использования:
```js
'use strict';

const gulp = require('gulp-v4');
const less = require('gulp-less');
const concat = require('gulp-concat');
const debug = require('gulp-debug');

gulp.task('styles', function(){
    gulp.src('frontend/styles/**/*.less', {base: 'frontend'})
        .pipe(debug())
        .pipe(less())
        .pipe(debug())
        .pipe(concat('all.css'))
        .pipe(debug())
        .pipe(gulp.dest('public'));
});
```
Результат:

```js
user@eyankina:~/PhpstormProjects/gulp$ gulp styles
[13:59:20] Using gulpfile ~/PhpstormProjects/gulp/gulpfile.js
[13:59:20] Starting 'styles'...
[13:59:20] gulp-debug: frontend/styles/account_login.less
[13:59:20] gulp-debug: frontend/styles/account_login.css
[13:59:20] gulp-debug: frontend/styles/account_signup.less
[13:59:20] gulp-debug: frontend/styles/account_signup.css
[13:59:20] gulp-debug: 2 items
[13:59:20] gulp-debug: 2 items
[13:59:20] gulp-debug: frontend/all.css
[13:59:20] gulp-debug: 1 item

```

**Проверка режима сборки (development)**

```js
const isDevelopment = !progress.env.NODE_ENV || progress.env.NODE_ENV == 'development';
```

**Очищение папки `public` перед сборкой**
1) `npm i del` - установка модуля `del`
2) Создание и вызов задачи `clean` перед сборкой:
```js
...
const del = require('del');
...
gulp.task ('clean', function() {
    return del('public');
});
gulp.task ('build', gulp.series('clean', 'styles'));
```

**SourceMap** - плагин, сохраняющий пути к ресурсам, которые объединяются в один файл, позволяющий просматривать в браузере во вкладке `sources` не только собранный единый файл стилей, но так же и остальные файлы, из которых он собран.

![Просмотр исходных файлов со стилями в окне отладки](https://cdn1.savepice.ru/uploads/2019/7/4/a2406b80ca913b29c7bc0af5aa65ffcf-full.png)

# Инкрементальная сборка

***Инкрементальная сборка стилей***

- отслеживание и синхронизация в `public` изменений в исходных файлах.

Использование: 

```js
gulp.task ('watch', function() {
    gulp.watch('frontend/styles/**/*.*', gulp.series('styles'))
    gulp.watch('frontend/assets/**/*.*', gulp.series('assets'))
});
```

Пересборка происходит быстро, поскольку у модуля `styles` есть свой кэш, содержащий скомпилированный вариант, т.е. заново собирается только файл, который был изменен.

***Инкрементальная сборка assets***

Пересборка происходит медленно, поскольку кэширования не происходит. При любом изменении в `assets` происходит пересборка всех файлов. Это не правильно.

Решение: заменять только новые файлы или с новой датой модификации: `since: gulp.lastRun('assets')`

```js
gulp.task('assets', function(){
    return gulp.src('frontend/assets/**/*.*', {since: gulp.lastRun('assets')}, {base: 'frontend'})
        .pipe(newer('public'))
        .pipe(gulp.dest('public'));
});
```

# Оптимизация

***gulp-newer*** - плагин, подключающийся в цепочку (принимающий директорию `public`), получающий из src файлы в потоке, пропускающий далее только новые файлы или файлы с новой датой модификации. Служит фильтром, пропускающим только измененные файлы.

```js
...
const newer = require('gulp-newer');
...
gulp.task('assets', function(){
    return gulp.src('frontend/assets/**/*.*', {since: gulp.lastRun('assets')}, {base: 'frontend'})
        .pipe(newer('public'))
        .pipe(gulp.dest('public'));
});
```
# Browser-Sync

- плагин, подгружает в браузер изменения в файлах, синхронизирует действия на сайте, выполняемые в других браузерах

```js
...
const browserSync = require('browser-sync').create();
...
gulp.task('serve', function(){
    browserSync.init({
        server:'public'
    });
});
```
Сервер отдает html-файл, добавляя в него скрипт, который отслеживает изменения.

Есть возможность включить опцию `proxy`. В таком случае, браузер будет отправлять запросы `browser-sync`, который отправляет их бэкенду, который возвращает html, в который `browser-sync` будет вставлять скрипт и возвращать браузеру. Функция `browserSync.reload` заставляет `browser-sync` передать изменения на клиент.

```js
gulp.task('serve', function(){
    browserSync.init({
        server:'public'
    });

    browserSync.watch ('public/**/*.*').on('change', browserSync.reload);
});
```

# Обработка ошибок в файлах

`Gulp` использует внутри себя библиотеку `async-done`, которая запускает задачи и ждет из выполнения, а также оборачивает вызов в домены, благодаря которым ловятся ошибки синтаксиса исходных файлов. 

Для того, чтобы вывод ошибок был более красочным и подробным, можно использовать плагин `gulp-notify`.

***gulp-notify*** - плагин для уведомлений.
Данный плагин удобно использовать с ***gulp-plumber***, который возвращает специальный поток (ничего с данными не делает, просто передает дальше), добавляет обработчик ошибок тому потоку, к которому он применен. Таким образом, он заменяет обычный поток данных на свой и так далее по цепочке обработок, добавляя на каждом этапе метод `onError()` для возможности отлова ошибки.

```js
const notify = require('gulp-notify');
const plumber = require('gulp-plumber');
...
gulp.task('styles', function(){
    return gulp.src('frontend/styles/**/*.less', {base: 'frontend'})
        .pipe(plumber({
            errorHandler:notify.onError(function(err){
                return {
                    title: 'Styles',
                    message: err.message
                };
            })
        }))
        .pipe(gulpIf(isDevelopment, sourceMap.init()))
        .pipe(less())
        ...
});
```
Добавляя его перед всеми этапами обработки данных, можно добиться отлова ошибки на каждом из них.

***multipipe***
- плагин, возвращающий поток, который обернут таким образом, что ошибки будут передаваться с возможностью записи/чтения из него.

Установка:

`npm i multipipe`

Использование:

```js
const multipipe = require('multipipe');
...
gulp.task('styles', function(){

    return multipipe(
        gulp.src('frontend/styles/**/*.less', {base: 'frontend'}),
        gulpIf(isDevelopment, sourceMap.init()),
        less(),
        concat('all.css'),
        gulpIf(isDevelopment, sourceMap.write()),
        gulp.dest('public')
    ).on('error', notify.onError());
});
```

# Создание плагинов

Для того, чтобы написать гальп-плагин, необходимо создать свой поток. 

***through2*** - нативный модуль для создания потоков.
```js
'use strict';
...
const gulp = require('gulp');
const through2 = require('through2').obj;

gulp.task('assets', function () {
    return gulp.src('frontend/assets/**/*.*')
        .pipe(through2(function (file, enc, callback) { //асинхронная ф-я
            //
            callback(...)
        }))
        .pipe(gulp.dest('public'))
});
```
***eslint*** - проверка качества кода
```js
.pipe(eslint()) - пропускает каждый файл через `eslint`, проверяет и сохраняет результат в свойство `file.eslint`
``` 
`eslint.format()` - проверяет все файлы и, если у них есть `eslint` с ошибкой, то выводить.

`eslint.failAfterError()` - проверяет все файлы, если есть хоть 1 с ошибкой, то будет выход из программы с кодом 1.

Для того, чтобы проверка происходила быстрее, можно запоминать результаты и записывать в файл. Тогда при следующей проверке, они будут браться из него. 

```js
'use strict';

const gulp = require('gulp');
const eslint = require('gulp-eslint');
const through2 = require('through2').obj;
const fs = require('fs');
const gulpIf = require('gulp-if');
const combine = require('stream-combiner2').obj;

gulp.task('lint', function () {

    //результаты проверок запоминаются в переменные
    let eslintResults = {};
    let cacheFilePath = process.cwd() + '/tmp/lintCache.json';

    //предполагаем, что файл с кэшем уже есть.
    try {
        eslintResults = JSON.parse(fs.readFileSync(cacheFilePath));
    } catch (e) {
    }

    //если файл в кэше есть - берем оттуда, если нет-пропускаем через eslint
    return gulp.src('frontend/**/*.js', {read: false})
        .pipe(gulpIf(function(file) {
            //если есть данная строка в кэше (свойство)
            eslintResults[file.path] &&
            //и если время модификации кэша совпадает с временем модификации файла
            eslintResults[file.path].mtime == file.stat.mtime.toJSON();
        },
            //streamTrue
            //достать из кэша данные eslint
            through2(function (file, enc, callback) {
                file.eslint = eslintResults[file.path].eslint;
                callback(null, file);
            }), 
            //streamFalse
            //прочитать файл, пропустить через eslint, сохранить результаты в кэш
            combine(
                //чтение файла
                through2(function(file, enc, callback) {
                    file.contents = fs.readFileSync(file.path);
                    callback(null, file);
                }),
                //проверка файла через eslint
                eslint(),
                //запись результата в кэш
                through2(function(file, enc, callback) {
                    //записываются результаты проверки
                    eslintResults[file.path] = {
                        //сам файл
                        eslint: file.eslint,
                        //дата модификации
                        mtime: file.stat.mtime
                    };
                    callback(null, file);
                })
            )
        ))
        .pipe(eslint.format())
        .on('end', function() {
            //обычная синхронная запись
            fs.writeFileSync(cacheFilePath, JSON.stringify((eslintResults)));
        });
});
```

# Организация gulpfile'а

Для удобства чтения гальп-файл принято разбивать на отдельные модули (файлы) для каждой задачи. Для сокращения времени сборки можно подключать такие модули не при загрузке гальп-файла, а лениво (по мере необходимости). 
Для того, чтобы не подключать сразу все необходимые плагины в шапке модуля, можно использовать модуль ***gulp-load-plugins***, который вызывает плагин по мере необходимости. 

***gulp-load-plugins*** - модуль, ищущий по определенному шаблону в `package.json` необходимый для подключения плагин. Например, вместо `require('gulp-if')` можно использовать `$.if`.

Пример красивого разделения gulpfile:

***gulpfile.js***

```js
'use strict';

const gulp = require('gulp-v4');

function lazyRequireTask(taskName, path, options) {
    options = options || {};
    options.taskName = taskName;
    gulp.task(taskName, function(callback) {
        //при вызове задачи она выполняется, подключается всё, что нужно
        let task = require(path).call(this, options);
        //возвращенной задаче передается управление
        return task(callback);
    })
}

lazyRequireTask('style', './tasks/styles',
    {src: 'frontend/styles/**/*.less'
    });

```

***styles.js***

```js
'use strict';

const $ = require('gulp-load-plugins')();

const gulp = require('gulp-v4');
const multipipe = require('multipipe');


const isDevelopment = !process.env.NODE_ENV || process.env.NODE_ENV == 'development';

module.exports = function(options) {

    return function () {
        return multipipe(
            gulp.src(options.src),
            $.if(isDevelopment, $.sourcemaps.init()),
            $.less(),
            $.concat('all.css'),
            $.if(isDevelopment, $.sourcemaps.write()),
            gulp.dest('public')
        ).on('error', $.notify.onError());
    };
};
```

# Почему картинки (ресурсы) Not Found (404)? (Популярная проблема сборки)

Очень часто получается, что по прописанному в стилях пути (к картинкам, шрифтам, и т.п.) сборщик не находит необходимых ресурсов. Такая проблема происходит со всеми препроцессорами! Дело в том, что url к картинке, прописанный в исходном файле стилей (less, sass) является рабочим. Однако, при сборке, он копируется в конечные файлы стилей (css) и больше не ведет к необходимым ресурсам. Когда в index.styl импортируются какие-то стили, то не учитывается, что пути, которые в них прописаны, задаются относительно их директорий. 

Пример изменения расположения файлов после сборки:    
     
<img src="https://cdn1.savepice.ru/uploads/2019/7/10/64636993932500a3992be8c702309b4a-full.png" width="40%">
<img src="https://cdn1.savepice.ru/uploads/2019/7/10/2686be81ab5b4ea3783dcc3f09c04bd0-full.png" width="40%">

![было](https://cdn1.savepice.ru/uploads/2019/7/10/64636993932500a3992be8c702309b4a-full.png) ![стало](https://cdn1.savepice.ru/uploads/2019/7/10/2686be81ab5b4ea3783dcc3f09c04bd0-full.png)

После сборки образовался единый файл со стилями, который находится вне директорий с картинками. Таким образом, пути к ресурсам, прописанные в исходных стилях больше не подходят. 

Решением этой проблемы является переписывание url-ов. Для препроцессора `stylus` есть встроенная функция `resolver`, которая адаптирует url под новое месторасположение файла.

```js
'use strict';

const $ = require('gulp-load-plugins')();

const gulp = require('gulp-v4');
const multipipe = require('multipipe');
const resolver = require('stylus').resolver;

const isDevelopment = !process.env.NODE_ENV || process.env.NODE_ENV == 'development';

module.exports = function(options) {

    return function () {
        return multipipe(
            gulp.src(options.src),
            $.if(isDevelopment, $.sourcemaps.init()),
            $.stylus({
                define: {
                    url: resolver()
                }
            }),
            $.concat('all.css'),
            $.if(isDevelopment, $.sourcemaps.write()),
            gulp.dest('public')
        ).on('error', $.notify.onError());
    };
};
```
**Работа с svg-спрайтами**

***gulp-svg-sprite*** - плагин для работы с svg-спрайтами, умеет рендерить для всех основных препроцессоров.

# Продакшн сборка

Для прод-сборки имеет смысл отключить `source-map`, добавить минификацию стилей (модуль `gulp-cssnano`) и хэш ресурсов, чтобы избежать проблем с кэшированием (плагин `gulp-rev`).

***gulp-rev*** - плагин, подсчитывающий хэш для каждого файла, добавляющий его к имени файла.