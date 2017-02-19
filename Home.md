## TODO, (initial) purpose, notes to self for this fork
# squaring

initial todo list (notes to self)

* [x] clone from orig
* [ ] clone locally, compile ok
 * so far, not compiling smoothly
* [ ] run tests (are there any?)
* [x] init ci (at least/ initially re-use travis config, new/our project?)
 * had to adjust clang versions in travis.yml, to one that actually exists and seemed to be used during compiling (3.5)
* [x] gather squaring info, link(s) -> http://theinstructionlimit.com/squaring-the-thumbsticks
* [ ] find how jstest saves configurations
 * [x] test with controller - modify something, test in some program/ game with jstest open, repeat with jstest closed after mod
   * results were negative, config didnt even work in RL when jstest was open 
   * jstest works with other non-steam games, f.ex changing mapping works, but not with steam
   * **can't override steam re input: showstopper...**
 * [ ] identify place in code for saving changes...
* [ ] understand math/algorithms behind squaring
* [ ] add squaring button/ field - be able to turn on/off, specify inner roundness
 * [ ] identify place in code for putting gui elements, add f.ex placeholder text ("SQUARING HERE...")
 * [ ] create a new squaring widget for xbox controller GUI in the gtk based jstest - copy/ paste, probl, from other widgets - also take a look at GTK+ docs

