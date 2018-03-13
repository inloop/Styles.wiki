![alt text](https://imgur.com/download/rvaWqH3 "Styles - A declarative and type-safe framework for beautiful applications")
<sup>Artwork: <a href="https://www.webumenia.sk/dielo/SVK:SNG.K_8572">Josef Čapek - 7. Povídání o pejskovi a kočičce (7/43)</a></sup>

# Styles
<p>Styles is a powerful framework which helps you to centralize the <b>styling</b> of your app. If you ever experienced difficulties by changing overall app background color, modifying general layout setup, setting layer properties, borders or even applying various effects to texts, here you are. <b>Try styles and never ever let design changes to be your nightmare.</b></p>

<div align="center">
    <!-- Travis-CI -->
    <a href="https://travis-ci.org/inloop/Styles">
        <img src="https://travis-ci.org/inloop/Styles.svg?branch=master"
          alt="Travis-CI" />
    </a>
  <!-- Version -->
  <a href="http://cocoapods.org/pods/Styles">
    <img src="https://img.shields.io/cocoapods/v/Styles.svg?style=flat"
      alt="Version" />
  </a>
  <!-- License -->
  <a href="http://cocoapods.org/pods/Styles">
    <img src="https://img.shields.io/cocoapods/l/Styles.svg?style=flat"
      alt="License" />
  </a>
  <!-- Platform -->
  <a href="http://cocoapods.org/pods/Styles">
    <img src="https://img.shields.io/cocoapods/p/Styles.svg?style=flat"
      alt="Platform" />
  </a>
  <!-- Swift version -->
  <a href="http://cocoapods.org/pods/Styles">
    <img src="https://img.shields.io/badge/swift-4-orange.svg"
      alt="Swift version" />
  </a>
</div>

## Features
- __declarative__: You describe the style, framework will do the rest
- __type-safe__: Type system will help you describe your style
- __plays nice with UIAppearance__: In fact its designed for it.
- __usable as settable property__:  Not only works as UIAppearance proxy, but also as settable property
- __supports UIControl states and UITextField editing__: You're gonna ❤︎ it.
- __saves you from the `NSAttributedString`<sup><sup>[1](#soso)</sup></sup>__: Just work with `String`s.
- __text, color and layer properties__: Custom line height, letter spacing, corners? Me gusta.
- __supports Styles updating__: Design base style for you app and update it on the fly as needed.

<sub><sub><a name="soso">1</a>: In some cases.</sub></sub>

## Requirements
- iOS 10.0+
- Xcode 9.2+
- Swift 4.1+

## Usage guides
* [ViewStyle](https://github.com/inloop/Styles/wiki/ViewStyle)
* [TextStyle](https://github.com/inloop/Styles/wiki/ViewStyle)