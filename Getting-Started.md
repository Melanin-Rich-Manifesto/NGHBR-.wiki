We're installing:

asdf for our dart, flutter and ruby runtimes
android sdk for command line util sdkmanager
android studio to build flutter apps for android
intel haxm to help speed up flutter rendering
adoptopenjdk8 prebuilt java binary to make sure the above android stuff works


brew install asdf
brew cask install android-sdk
brew cask install android-studio
brew cask install intel-haxm
brew cask install adoptopenjdk8

asdf runtimes
There are three steps for asdf, but this won't take long except depending on your download speed.

export ASDF_DIR=$(brew --prefix asdf) if on mac

1) Install the asdf plugins for dart, flutter and ruby

asdf plugin add dart https://github.com/patoconnor43/asdf-dart.git
asdf plugin-add flutter
asdf plugin add ruby https://github.com/asdf-vm/asdf-ruby.git

 Install the actual runtimes

 

asdf install dart 2.7.0
asdf install flutter 1.12.13+hotfix.7-stable 
asdf install ruby 2.3.7

Cocoapods install on macOS 
gem install cocoapods

install pod deps
pod setup

