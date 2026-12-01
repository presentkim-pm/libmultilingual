<div align="center">
  <a href="https://github.com/presentkim-pm/libmultilingual" target="_blank">
    <img src="https://raw.githubusercontent.com/presentkim-pm/libmultilingual/main/assets/icon.png" alt="Logo" width="80" height="80"/>
  </a>
  <h1>libmultilingual :: Translator</h1>
</div>

## :tada: Overview

> This document describes how to use it based on the implementation class of TranslatorHolder.

-----
<br/>

## :book: What does provides?

This trait provides the following methods:

```php
/**
 * @param string                          $str original string
 * @param array<string|Stringable|number> $params translate parameters
 *
 * @return string the translated string
 */
public function translate(string $str, array $params = []) : string

/**
 * @param string $locale translate language locale
 * (Otherwise same as above)
 */
public function translate(string $str, array $params = [], string $locale) : string

/**
 * @param object $user translate target
 * (Otherwise same as above)
 */
public function translate(string $str, array $params = [], object $user) : string

public function getLanguages() : Language[]

public function getLocaleList() : string[]

/** @return Language if $locale is null, return fallback language */
public function getLanguage(?string $locale = null) : Language

public function getFallbackLanguage() : Language

public function setFallbackLanguage(Language $fallbackLanguage) : void

public function addLanguage(Language $language) : void

public function removeLanguage(string $locale) : void

public function hasKey(string $key, ?string $locale = null) : bool
```

[See source](https://github.com/presentkim-pm/libmultilingual/blob/main/src/kim/present/libmultilingual/Translator.php)

-----
<br/>

## :book: How to use?

If you have implemented TranslatorHolder or creating Translator, you are all set.  
Now it remains only to use the translator.

> **Note** `Translator::translate` has three usages.
>
> 1. `translate(string, string[]) : string`  
     > translate messages that match the server's language settings  
     > <br/>
> 2. `translate(string, string[], object $user) : string`  
     > translate messages that match the player's language settings  
     > <br/>
> 3. `translate(string, string[], string $locale) : string`  
     > translate messages that match the given locale code

You can use any of the methods above.

> ```php  
> //Example source that sends a basic server introduction when the player join
> public function onPlayerJoin(PlayerJoinEvent $event) : void{  
>     $player = $event->getPlayer();  
>     $player->sendMessage($this->getTranslator()->translate("basic.server.introduction", [], $player));  
> }
> ```  

-----
<br/>

## :book: Korean particles (josa)

A placeholder can carry a Korean particle after a colon.
The value of the parameter is followed by the form of the particle that fits its last sound.

| Placeholder   | `사과` (no final consonant) | `책` (final consonant) | `서울` (final ㄹ) |
|---------------|-----------------------------|------------------------|-------------------|
| `{%0:을/를}`  | `사과를`                    | `책을`                 | `서울을`          |
| `{%0:은(는)}` | `사과는`                    | `책은`                 | `서울은`          |
| `{%0:(으)로}` | `사과로`                    | `책으로`               | `서울로`          |

```ini
commands.example.attack.success = {%0:을/를} {%1}의 대미지로 공격했습니다
```

```php
$translator->translate("commands.example.attack.success", ["Steve", 5], "kor"); // "Steve를 5의 대미지로 공격했습니다"
```

- The formats `A/B`, `A(B)` and `(X)Y` are supported, in either order. A suffix without any of them is appended as is.
- A name works the same as a position: `{%name:이/가}`.
- When the last sound is unknown (an empty value, only symbols), both forms are written: `을(를)`, `(으)로`.
- If the parameter does not exist, the whole placeholder is left untouched.
- The particle is picked by [`Josa::pick()`](https://github.com/presentkim-pm/kor-string-formatter) of
  `presentkim/kor-string-formatter`, which you can also call directly.
