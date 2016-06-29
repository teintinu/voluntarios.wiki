# sublime 
+ instalação
  + Terminal  
   
>      sudo add-apt-repository ppa:webupd8team/sublime-text-3
>      sudo apt-get update
>      sudo apt-get install sublime-text-installer
  + [Download do site](https://www.sublimetext.com/3)

+ configurar
  + [Preferences > Settings - User]

>       "font_face": "Source Code Pro",
>       "font_size": 12,
>       "ignored_packages": ["Vintage"],
>       "tab_size": 2,
>       "translate_tabs_to_spaces": true,
>       "trim_trailing_white_space_on_save": true,
>       "word_wrap": false,
>       "bold_folder_labels": true,
>       "save_on_focus_lost": true,
>       "highlight_line": true

+ Package Control 
  + [View > Show Console]

    `import urllib.request,os,hashlib; h = '2915d1851351e5ee549c20394736b442' + '8bc59f460fa1548d1514676163dafc88'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)`

+ Packages (Ctrl + Shift + P)
  + TypeScript
  + Imba
  + EditorConfig

# Execução
  + npm install
  + npm run dev

# [instalar appengine GO](https://cloud.google.com/appengine/docs/go/quickstart)



