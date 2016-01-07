getConsumer = (packageName, provider) ->
  (fn) ->
    atom.packages.onDidActivatePackage (pack) ->
      return unless pack.name is packageName
      service = pack.mainModule[provider]()
      fn(service)

consumeVimModePlus = getConsumer 'vim-mode-plus', 'provideVimModePlus'
