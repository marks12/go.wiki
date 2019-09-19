# Внимание - это неофициальная документация. Пользуйтесь https://github.com/golang/go/wiki

Добро пожаловать в  Go wiki, информационную коллекцию о [языке программирования Go](https://golang.org/). [Замечательный Go](http://awesome-go.com/) - альтернативный отличный ресурс для Go программистов, курируемый Go сообществом.

## Вклад в развитие ##

* Настоящая вики страница - это ресурс, открытый для редактирования любым членом Go сообщества, имеющем учетную запись на GitHub. 
* Если вы хотите добавить новую страницу, пожалуйста сначала откройте запрос (issue) в репозитории [Go issue tracker](https://github.com/golang/go/issues) с префиксом 'wiki' для того что бы предложить дополнение. Четко укажите почему контент не вписывается ни в одну из существующих страниц.
* Поскольку переименование страниц wiki может сделать внешние ссылки неработоспособными, пожалуйста открой запрос прежде чем переименовать или переместить любую wiki страницу.


Содержание
=================

+ [Начало работы с Go](#getting-started-with-go)
+ [Работа с Go](#working-with-go)
+ [Узнать больше о Go](#learning-more-about-go)
+ [Go сообщество](#the-go-community)
+ [Использование инструментов (toolchain)](#using-the-go-toolchain)
+ [Допольнительые страницы Go программирования](#additional-go-programming-wikis)
+ [Онлайн сервисы, которые работают с Go](#online-services-that-work-with-go)
+ [Поиск ошибок в Go программах и продуктах](#troubleshooting-go-programs-in-production)
+ [Вклад в Go проект](#contributing-to-the-go-project)
+ [Информация о платформе](#platform-specific-information)
+ [Информация о релизе](#release-specific-information)
+ [Вопросы](Questions)

## Начало работы с Go

  - [The Go Tour](http://tour.golang.org) - это лучшее место для старта.
  - [Эффективный Go](https://golang.org/doc/effective_go.html) поможет вам изучить как писать характерный (идиоматический) код Go.
  - [Go стандартная библиотека документации](https://golang.org/pkg/) ознакомьтесь со стандратной библиотекой документации.
  - [Использование онлайн-площадки тестирования Go](http://play.golang.org) проверить Go программы в браузере.
  - Все еще не убежден? Посмотрите список [Go Users](GoUsers) и несколько историй успеха [Success stories](SuccessStories). Мы также собрали длинный список причин [почему вы должны попробовать Go](whygo).
  - Читайте о компаниях которые [переключились с других языков на Go](https://github.com/golang/go/wiki/FromXToGo).

##  Работа с Go

Готовы писать Go код самостоятельно? Ниже несколько ссылок, которые помогут вам начать.

  - Установка и настройка окружения
    - Начните здесь: [Официальная документация по установке](https://golang.org/doc/install)
    -  Если вы предпочитаете устанавливать из исходников, [сначала прочтите это](https://golang.org/doc/install/source).
      - [InstallFromSource](InstallFromSource) - ДОполнительные советы по установке из исходников.
    - Вы пользователь Windows? [Установите и настройте Go, Git и Atom для Windows](https://github.com/abourget/getting-started-with-golang)
    - Пользователь Mac? [Как начать с Go](https://howistart.org/posts/go/1) - Пошаговое руководство по установке  Go и создания вашего первого веб сервиса.
    - Есть проблемы с установкой? [InstallTroubleShooting](InstallTroubleShooting)
    - Убедитель что у вас есть [$GOPATH окружение и переменные установлены корректно](https://golang.org/doc/install/source#gopath)
      - Если вам нужны допольнительные советы по использованию [$GOPATH, переходите](GOPATH).
    - [MultipleGoRoots](MultipleGoRoots) - Больше дополнительной информации по работе с несколькими go установка ми и `$GOROOT` переменными.
  - [Go IDEs и редакторы](IDEsAndTextEditorPlugins) - Информация о том как использовать привычные редакторы для Go.
  - [Утилиты для работы с Go кодом](CodeTools) - Форматирование, стандартизация (linting), проверка, рефакторинг, навигация и визуализация.
  - Поиск Go библиотек и пакетов
    - Начните здесь: [Go проект с открытым исходны кодом](Projects).
    - Поиск Go пакетов: [godoc.org](http://godoc.org)
    - Визуализация [Go open source package graph](https://anvaka.github.io/pm/#/galaxy/gosearch?l=1)
  - [Управление вашими зависимостями](PackageManagementTools) - Обзор инструментов, которые вы можете использовать для управления сторонними пакетами (vendoring).
  - Публикация Go пакетов и кода
    - Готовы опубликовать пакет? [Начните здесь.](PackagePublishing)
    - [Go контрольный список](https://github.com/matttproud/gochecklist) - Комплексная инстркция для публикации проекта.
    - [Как расположить элементы GitHub репы](GitHubCodeLayout) сделайте это простым и понятным для других Go испльзующих `go get` команду.
    - [Go Package, Go](https://johnsto.co.uk/blog/go-package-go) - Несколько рекомендация по подготовке Go пакетов для легкого использования.

## Изучить больше о Go

Если у вас есть обзор языка, вот ресурсы, которые вы можете использовать, чтобы узнать больше.

  - [Learning Go](Learn) - коллекция ресурсов для изучения Go - от начинающего к профессионалу.
    - [Лучшие практики для новых Go разработчиков](https://medium.com/@IndianGuru/best-practices-for-a-new-go-developer-8660384302fc) - Советы от членов сообщества Go.
    - [Серверное программирование](LearnServerProgramming) - Создание web, мобильных и API серверов.
    - [Подробнее о параллелизме](LearnConcurrency)
    - [Подробнее об обработке ошибок](LearnErrorHandling)
    - [Подробнее о тестировании](LearnTesting)
    - [Подробнее о мобильной разработке - Android и iOS](Mobile)
  - [Книги](Books) - Список книг р Go, котороые были опубликованы (ebook, paper)
  - [Блоги](Blogs) - Блоги о Go
    - [Подкасты](Podcasts) - Подкасты и эпизоды с участием Go
  - Видео, пазъяснения и презентации
    - [GopherVids](http://gophervids.appspot.com/) это поисковой индекс видео о Go.
    - [GoTalks](GoTalks) - Коллекция докладов с Go конференций и митапов.
    - [Screencasts](Screencasts)
  - [Статьи](Articles) - Коллекция статей поможет вам больше узнать о Go.
  - [Тренинги](Training) - Бесплатные и коммерческие, онлайн и очные тренинги о Go.
  - [Программы университетов](Courses) - Список программ обучения (CS) по использованию Go.    
  - [Ресурсы для не-English слушателей](NonEnglish)

## Сообщество Go

Есть несколько мест где вы можете найти гоферов (Gophers) онлайн. Что бы узнать о том, что значить быть членом  Go сообщества, прочтите [заметки Damian Gryski's  с конференции GolankUK 2015](https://medium.com/@dgryski/the-go-community-f0d00e3a19e) или посмотрите [Заключительное выступление Andrew Gerrand на конференции GopherCon 2015](https://www.youtube.com/watch?v=0ht89TxZZnk).


- Где гоферов найти онлайн:
  - [Go форум](https://forum.golangbridge.org/) - Многоцелевой дискуссионный форум Go сообщества.
  - [Gophers Slack канал](http://gophers.slack.com/) - Для общения в реальном времени ([запросить членство](http://blog.gopheracademy.com/gophers-slack-community/)).
  - [Golang новости](http://golangnews.com) - Следить за новостями Go программирования.
  - Здесь также есть [/r/golang](http://reddit.com/r/golang) sub-reddit.
  - В Twitter-е, подпишитесь на [@golang](https://twitter.com/golang) учетную запись и следите за [#golang](https://twitter.com/search?q=%23golang&src=typd) хэштегом.
  - У нас также есть страница на [Stack Overflow](http://stackoverflow.com/tags/go) для Go Q&A.
  - Любители матрицы приглашаются присоединиться [#Go:matrix.org](https://riot.im/app/#/room/#Go:matrix.org).
  - Пользователи Discord приветствуются на [Discord Gophers](https://discord.gg/VF92f7M) сервере. 
  - Пользователи Hashnode говорят и пишут о Go в [Hashnode Go сообществе](https://hashnode.com/n/go).
- Списки рассылки
  - Списки рассылки для Go пользователей это [golang-nuts](https://groups.google.com/forum/#!forum/golang-nuts) - очень большой трафик.
    - Прежде чем писать, [проверьте есть ли уже ответ на](http://stackoverflow.com/tags/go), затем прочтите [эти совета о том как задавать правильные вопросы](HowToAsk)
  - Для обсуждения ядра Go opensource проекта, присоединяйтесь [golang-dev](https://groups.google.com/forum/#!forum/golang-dev).
  - Для получения только наших релизных анонсов, присоединяйтесь [golang-announce](https://groups.google.com/forum/#!forum/golang-announce)
- Группы пользователей и встречи [Go встречи во множестве городов](http://www.meetup.com/find/?allMeetups=false&keywords=golang&radius=Infinity&userFreeform=Sunnyvale%2C+CA&mcId=z94086&mcName=Sunnyvale%2C+CA&sort=recommended&eventFilter=mysugg)
    - [GoBridge](http://golangbridge.org) - Добровольцы помогают недопредставленным сообществам получать технические навыки и развивать многообразие Go.
    - [Женскй Go](http://www.womenwhogo.org/)
    - Посмотрите здесь для получения [дополнительной информации GoUserGroups](GoUserGroups)
    - [GoDiscourse](https://github.com/godiscourse/godiscourse) - Go Discourse это форум opensource основанный на Go от `hello world`.
- [Conferences](Conferences) - A list of upcoming and past Go conferences and major events.
- [Companies using Go](GoUsers) - A comprehensive list of companies using Go throughout the world.
- Learn more about the [Go Gopher images](Gopher) by Renee French.

## Using the go toolchain

  - Start with the standard documentation for the `go` command [available here](https://golang.org/cmd/go/)
  - Start here for to learn about [vendoring](https://golang.org/cmd/go/#hdr-Vendor_Directories).
  - See also [PackageManagementTools](PackageManagementTools) for package management tools.
  - [Cross Compilation](https://rakyll.org/cross-compilation/)
  - Shared libraries and Go (buildmode)
    - [Go Shared Libraries](https://github.com/jbuberel/buildmodeshared) - Examples for creating and using shared libraries from Go and Python.
    - [Sharing Go Packages with C](http://blog.ralch.com/tutorial/golang-sharing-libraries/) - by [@ralch](https://twitter.com/ralch).
    - [Calling Go libraries from Python](https://blog.filippo.io/building-python-modules-with-go-1-5/) - by Filippo Valsorda
    - [Calling Go libraries from Ruby](http://c7.se/go-and-ruby-ffi/) - by Peter Hellberg
    - [Calling Go libraries from Swift](https://rakyll.org/swift/) - by Jaana Burcu Dogan
    - [Build a Ruby Gem with a Go native extension](http://blog.paracode.com/2015/08/28/ruby-and-go-sitting-in-a-tree) - by @jondot
    - [gohttplib](https://github.com/shazow/gohttplib) - An experiment in using Go 1.5 buildmode=c-shared.
  - See the wikis below for additional details:
    - [GoGetTools](GoGetTools)
    - [GoGetProxyConfig](GoGetProxyConfig)
    - [cgo](cgo)
    - [CompilerOptimizations](CompilerOptimizations)
    - [GccgoCrossCompilation](GccgoCrossCompilation)
    - [GcToolchainTricks](GcToolchainTricks)
    - [GoGenerateTools](GoGenerateTools)
    - [Go Tooling Essentials](https://rakyll.org/go-tool-flags/) - by Jaana Burcu Dogan
    
## Additional Go Programming Wikis

  - [Why Go doesn't Support Generics: A Summary of Go Generics Discussions](https://docs.google.com/document/d/1vrAy9gMpMoS3uaVphB32uVXX4pi-HnNjkMEgyAHX4N4/preview) - Start here before you join the debate.
  - Concurrency
    - [Timeouts](Timeouts) - Abandon async calls that take too long
    - [LockOSThread](LockOSThread)
    - [MutexOrChannel](MutexOrChannel) - When to use one vs the other
    - [RaceDetector](RaceDetector) - How to detect and fix race conditions
  - Working with Databases
    - [database/sql](http://go-database-sql.org/) - Online tutorial for working with the database/sql package.
    - [TUGTBDDAwG](https://vividcortex.com/resources/building-database-driven-apps-with-go/) - Guide to building data driven apps.
    - [SQLDrivers](SQLDrivers)
    - [SQLInterface](SQLInterface)
  - From other languages
    - [Go for Java Programmers](http://yourbasic.org/golang/go-java-tutorial/)
    - [Go for C++ Programmers](GoForCPPProgrammers)
  - Strings
    - [GoStrings](GoStrings)
    - [String Matching](http://blog.gopheracademy.com/advent-2014/string-matching/)
  - [Comments](Comments)
  - [CommonMistakes](CommonMistakes)
  - [Errors](Errors)
  - [GcToolchainTricks](GcToolchainTricks)
  - [Hashing](Hashing)
  - [HttpFetch](HttpFetch)
  - [HttpStaticFiles](HttpStaticFiles)
  - [InterfaceSlice](InterfaceSlice)
  - [Iota](Iota)
  - [MethodSets](MethodSets)
  - [PanicAndRecover](PanicAndRecover)
  - [Range](Range)
  - [RateLimiting](RateLimiting)
  - [Rationales](Rationales)
  - [SendingMail](SendingMail)
  - [SignalHandling](SignalHandling)
  - [SimultaneousAssignment](SimultaneousAssignment)
  - [SliceTricks](SliceTricks)
  - [Switch](Switch)
  - [TableDrivenTests](TableDrivenTests)


## Online Services that work with Go

If you're looking for services that support Go, here's a list to get you started.

  - Cloud Computing - Go is well supported on most cloud service providers.
    - [Amazon Web Services](https://github.com/aws/aws-sdk-go)
    - [Azure](https://github.com/Azure/azure-sdk-for-go)
    - [Digital Ocean](https://github.com/digitalocean/godo)
    - [GE Predix](https://github.com/geaviation/goboot-starter)
    - [Google Cloud Platform for Go](https://cloud.google.com/go)
    - [Heroku](https://github.com/heroku/heroku-buildpack-go)
    - [IBM Bluemix](https://developer.ibm.com/bluemix/2015/10/28/getting-started-with-golang-on-bluemix/)
    - [OpenStack](https://github.com/openstack/golang-client)
    - [Vscale](https://github.com/vscale/go-vscale)
    - [Aliyun](https://github.com/aliyun/alibaba-cloud-sdk-go)
    - See here for [information on additional providers](ProviderIntegration)
  - [Continuous Integration and Continuous Deployment](HostedContinuousIntegration) - Go is well supported by most CI/CD frameworks
  - Monitoring/Logging
    - [DeferPanic](http://deferpanic.com) - Dedicated Go application performance monitoring.
    - [OpsDash](https://www.opsdash.com/) - Go-based cluster monitoring platform.
  - Package and Dependency Management
    - [Gopkg.in](http://labix.org/gopkg.in) is a source for stable Go libraries, provided by Gustavo Niemeyer.

## Troubleshooting Go Programs in Production

  - Understand the performance of your Go apps using the [pprof package](http://blog.golang.org/profiling-go-programs)
  - Heap Dumps
    - [heapdump13](heapdump13)
    - [heapdump14](heapdump14)
    - [heapdump15](https://github.com/golang/go/wiki/heapdump15)

## Contributing to the Go Project

  - Start by reading the [Go Contribution Guidelines](https://golang.org/doc/contribute.html)
  - If you'd like to propose a change to the Go project, start by reading the [Go Change Proposal Process](https://github.com/golang/proposal)
    -  An archive of [design documents is also available](DesignDocuments)
  - Go releases happen on ~6 month intervals. [See here for more information](Go-Release-Cycle)
  - Want to know more about how the [Go source sub-repositories are structured?](SubRepositories)
  - The Go project requires that all code be reviewed before it is submitted.
    - Read more about our [code review practices](CodeReview)
    - If you're commenting on code under review, please read [these guidelines](CodeReviewComments)
  - Issues
    - Bug reports and feature requests should be filed using the [GitHub issue tracker](https://github.com/golang/go/issues)
    - Want to understand how we [handle issues that are reported?](HandlingIssues)
  - Project Dashboards
    - [Go Builds Dashboard info](DashboardBuilders)
    - [Performance Dashboard info](PerfDashboard)

## Platform Specific Information

  - See [MinimumRequirements](MinimumRequirements) for minimum platform requirements of current Go ports.
  - Considering porting Go to a new platform? [Read our porting policy first](PortingPolicy)
  - [Mobile](Mobile)
  - [Ubuntu](Ubuntu)
  - [Windows](Windows)
    - [WindowsBuild](WindowsBuild)
    - [WindowsCrossCompiling](WindowsCrossCompiling)
    - [WindowsDLLs](WindowsDLLs)
  - [GoArm](GoArm)
  - [ChromeOS](ChromeOS)
  - [Darwin](Darwin)
  - [DragonFly BSD](DragonFly-BSD)
  - [FreeBSD](FreeBSD)
  - [Linux](Linux)
  - [NativeClient](NativeClient)
  - [NetBSD](NetBSD)
  - [OpenBSD](OpenBSD)
  - [Plan 9](Plan9)
  - [Solaris](Solaris)

## Release Specific Information

  - [Go1point1Gotchas](Go1point1Gotchas)
  - [OlderVersions](OlderVersions)

Notes:

- Please refrain from changing the title of the wiki pages, as some of them might be linked to from [golang.org](https://golang.org) or other websites. 