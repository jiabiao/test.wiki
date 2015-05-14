var fs = new ActiveXObject("Scripting.FileSystemObject");
var shell = new ActiveXObject("WScript.Shell");
shell.CurrentDirectory = fs.GetParentFolderName(world.GetInfo(35));

function require(file) {
    eval(fs.OpenTextFile(file, 1).ReadAll());
};
var self = {};
self.Object = Object;
self.Array = Array;
self.Date = Date;
self.Error = Error;
self.Function = Function;
self.Math = Math;
self.Number = Number;
self.Object = Object;
self.RegExp = RegExp;
self.String = String;
self.TypeError = TypeError;
self.parseInt = parseInt;
require("lodash.js");
var _ = self._
