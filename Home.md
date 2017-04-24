![](http://www.glowscript.org/#/user/AdamOCJ/folder/Public/program/Slider-Iso)# The Mechanics Of Baseball Pitches
### A Project by Adam O'Connor Jamia

## Overview
In baseball, the pitcher's goal is to throw the ball in an agreed upon area near the batter, called the strike zone, but have the batter be unable to hit the ball with his bat. The way pitcher's attempt to do this is by throwing several different types of pitches that have varying speeds and trajectories. Pitcher's are able to throw these different pitches by altering the grip they have on the ball, changing some of the initial conditions of the baseball's flight. These initial conditions include the lateral velocity, the angular velocity, the rotation angle and the elevation angle. Once these initial conditions are set, several forces change the path of the baseball as it moves away from the pitcher. The main forces at play, and the ones that will be modeled and simulated in this project are gravity, the drag force, the magnus force and the lateral force.

### Gravity
This is he force that makes the ball accelerate down, toward the ground.

### The Drag Force
This is caused by the ball traveling through air and feeling a resistance. This causes the lateral velocity to decrease as the ball is slowed down.


### Fastball
![Fastball Horizontal](https://github.com/AdamOCJ/FinalProject/blob/master/fast-hor.png?raw=true)
![Fastball Vertical](https://github.com/AdamOCJ/FinalProject/blob/master/fast-vert.png?raw=true)
###  Slider
![Slider Horizontal](https://github.com/AdamOCJ/FinalProject/blob/master/slider-hor.png?raw=true)
![Slider Vertical](https://github.com/AdamOCJ/FinalProject/blob/master/slider-vert.png?raw=true)

[Animation]( http://www.glowscript.org/#/user/AdamOCJ/folder/Private/program/Finalproject1)
<div id="glowscript" class="glowscript">
<link type="text/css" href="http://www.glowscript.org/css/redmond/2.1/jquery-ui.custom.css" rel="stylesheet" />
<link href="http://fonts.googleapis.com/css?family=Inconsolata" rel="stylesheet" type="text/css" />
<link type="text/css" href="http://www.glowscript.org/css/ide.css" rel="stylesheet" />
<script type="text/javascript" src="http://www.glowscript.org/lib/jquery/2.1/jquery.min.js"></script>
<script type="text/javascript" src="http://www.glowscript.org/lib/jquery/2.1/jquery-ui.custom.min.js"></script>
<script type="text/javascript" src="http://www.glowscript.org/package/glow.2.4.min.js"></script>
<script type="text/javascript" src="http://www.glowscript.org/package/RSrun.2.4.min.js"></script>
<script type="text/javascript"><!--//--><![CDATA[//><!--
;(function() { var __rt=srequire('streamline/lib/callbacks/runtime').runtime(__filename, false),__func=__rt.__func,__cb=__rt.__cb; var RS_modules = {};
RS_modules.pythonize = {};

(function() {
  function strings() {
    var string_funcs, exclude, name;
    string_funcs = set("capitalize strip lstrip rstrip islower isupper isspace lower upper swapcase center count endswith startswith find rfind index rindex format join ljust rjust partition rpartition replace split rsplit splitlines zfill".split(" "));
    if (!arguments.length) {
      exclude = (function() {
        var s = RS_set();
        s.jsset.add("split");
        s.jsset.add("replace");
        return s;
      })(); }
     else if (arguments[0]) {
      exclude = Array.prototype.slice.call(arguments); }
     else {
      exclude = null; }  ;

    if (exclude) {
      string_funcs = string_funcs.difference(set(exclude)); } ;

    var RS_Iter0 = RS_Iterable(string_funcs);
    for (var RS_Index0 = 0; (RS_Index0 < RS_Iter0.length); RS_Index0++) {
      name = RS_Iter0[RS_Index0];
      (RS_expr_temp = String.prototype)[((((typeof name === "number") && (name < 0))) ? RS_expr_temp.length["+"](name) : name)] = (RS_expr_temp = RS_str.prototype)[((((typeof name === "number") && (name < 0))) ? RS_expr_temp.length["+"](name) : name)]; }; };  RS_modules.pythonize.strings = strings;
})();
function main(_) { var version, box, sphere, cylinder, pyramid, cone, helix, ellipsoid, ring, arrow, graph, compound, display, vector, print, arange, scene, RS_ls, m, C, rho, A, D, B, h, omega, phi, v0, angle, xvals, yvals, zvals, x, y, z, vx, vy, vz, scene1, floor, mound, rubber, strike_zone1, strike_zone2, strike_zone3, strike_zone4, ball1, result, strings, __this = this;
  function forcex(vx, vy, vz) {
    var RS_ls, V, dragx, magnusx, ax;
    "24";
    V = sqrt(Math.pow(vx, 2)["+"](Math.pow(vy, 2))["+"](Math.pow(vz, 2)));
    "25";
    dragx = 1["-u"]()["*"](D["/"](m))["*"](V)["*"](vx);
    "26";
    magnusx = B["*"](omega)["*"](vz["*"](sin(phi))["-"](vy["*"](cos(phi))));
    "27";
    ax = dragx["+"](magnusx);
    "28";
    return ax; };


  function forcey(vx, vy, vz) {
    var RS_ls, V, dragy, magnusy, ay;
    "31";
    V = sqrt(Math.pow(vx, 2)["+"](Math.pow(vy, 2))["+"](Math.pow(vz, 2)));
    "32";
    dragy = 1["-u"]()["*"](D["/"](m))["*"](V)["*"](vy);
    "33";
    magnusy = B["*"](omega)["*"](vx)["*"](cos(phi));
    "34";
    ay = dragy["+"](magnusy);
    "35";
    return ay; };


  function forcez(vx, vy, vz) {
    var RS_ls, V, dragz, gravity, magnusz, az;
    "38";
    V = sqrt(Math.pow(vx, 2)["+"](Math.pow(vy, 2))["+"](Math.pow(vz, 2)));
    "39";
    dragz = 1["-u"]()["*"](D["/"](m))["*"](V)["*"](vz);
    "40";
    gravity = 9.8["-u"]();
    "41";
    magnusz = B["*"](omega)["*"](vx)["*"](sin(phi));
    "42";
    az = dragz["+"](gravity)["+"](magnusz);
    "43";
    return az; };


  function RK4(x, y, z, vx, vy, vz) {
    var RS_ls, kx1, lx1, ky1, ly1, kz1, lz1, kx2, lx2, ky2, ly2, kz2, lz2, kx3, lx3, ky3, ly3, kz3, lz3, kx4, lx4, ky4, ly4, kz4, lz4;
    "46";
    kx1 = h["*"](forcex(vx, vy, vz));
    "47";
    lx1 = h["*"](vx);
    "49";
    ky1 = h["*"](forcey(vx, vy, vz));
    "50";
    ly1 = h["*"](vy);
    "52";
    kz1 = h["*"](forcez(vx, vy, vz));
    "53";
    lz1 = h["*"](vz);
    "55";
    kx2 = h["*"](forcex(vx["+"](0.5["*"](kx1)), vy["+"](0.5["*"](ky1)), vz["+"](0.5["*"](kz1))));
    "56";
    lx2 = h["*"](vx["+"](0.5["*"](kx1)));
    "58";
    ky2 = h["*"](forcey(vx["+"](0.5["*"](kx1)), vy["+"](0.5["*"](ky1)), vz["+"](0.5["*"](kz1))));
    "59";
    ly2 = h["*"](vy["+"](0.5["*"](ky1)));
    "61";
    kz2 = h["*"](forcez(vx["+"](0.5["*"](kx1)), vy["+"](0.5["*"](ky1)), vz["+"](0.5["*"](kz1))));
    "62";
    lz2 = h["*"](vz["+"](0.5["*"](kz1)));
    "64";
    kx3 = h["*"](forcex(vx["+"](0.5["*"](kx2)), vy["+"](0.5["*"](ky2)), vz["+"](0.5["*"](kz2))));
    "65";
    lx3 = h["*"](vx["+"](0.5["*"](kx2)));
    "67";
    ky3 = h["*"](forcey(vx["+"](0.5["*"](kx2)), vy["+"](0.5["*"](ky2)), vz["+"](0.5["*"](kz2))));
    "68";
    ly3 = h["*"](vy["+"](0.5["*"](ky2)));
    "70";
    kz3 = h["*"](forcez(vx["+"](0.5["*"](kx2)), vy["+"](0.5["*"](ky2)), vz["+"](0.5["*"](kz2))));
    "71";
    lz3 = h["*"](vz["+"](0.5["*"](kz2)));
    "73";
    kx4 = h["*"](forcex(vx["+"](kx3), vy["+"](ky3), vz["+"](kz3)));
    "74";
    lx4 = h["*"](vx["+"](kx3));
    "76";
    ky4 = h["*"](forcey(vx["+"](kx3), vy["+"](ky3), vz["+"](kz3)));
    "77";
    ly4 = h["*"](vy["+"](ky3));
    "79";
    kz4 = h["*"](forcez(vx["+"](kx3), vy["+"](ky3), vz["+"](kz3)));
    "80";
    lz4 = h["*"](vz["+"](kz3));
    "82";
    vx = vx["+"](1["/"](6)["*"](kx1["+"](2["*"](kx2))["+"](2["*"](kx3))["+"](kx4)));
    "83";
    x = x["+"](1["/"](6)["*"](lx1["+"](2["*"](lx2))["+"](2["*"](lx3))["+"](lx4)));
    "85";
    vy = vy["+"](1["/"](6)["*"](ky1["+"](2["*"](ky2))["+"](2["*"](ky3))["+"](ky4)));
    "86";
    y = y["+"](1["/"](6)["*"](ly1["+"](2["*"](ly2))["+"](2["*"](ly3))["+"](ly4)));
    "88";
    vz = vz["+"](1["/"](6)["*"](kz1["+"](2["*"](kz2))["+"](2["*"](kz3))["+"](kz4)));
    "89";
    z = z["+"](1["/"](6)["*"](lz1["+"](2["*"](lz2))["+"](2["*"](lz3))["+"](lz4)));
    "90";
    return RS_list_decorate([x,y,z,vx,vy,vz,]); }; var __frame = { name: "main", line: 32 }; return __func(_, this, arguments, main, 0, __frame, function __$main() { version = RS_list_decorate(["2.4","glowscript",]); Array.prototype["+"] = function(r) { return this.concat(r); }; window.__GSlang = "vpython"; box = vp_box; sphere = vp_sphere; cylinder = vp_cylinder; pyramid = vp_pyramid; cone = vp_cone; helix = vp_helix; ellipsoid = vp_ellipsoid; ring = vp_ring; arrow = vp_arrow; graph = vp_graph; compound = vp_compound; display = canvas; vector = vec; print = GSprint; arange = range; scene = canvas(); strings = RS_modules.pythonize.strings; strings(); "2"; m = 0.145; "3"; C = 0.5; "4"; rho = 1.225; "5"; A = pi["*"](Math.pow((0.0075["/"](2)), 2)); "6"; D = rho["*"](C)["*"](A)["/"](2); "7"; B = 4.1["*"](Math.pow(10, 4["-u"]())); "8"; h = 0.0001; "11"; omega = 1800["*"](2)["*"](pi)["/"](60); "13"; phi = 0["*"](pi)["/"](180); "15"; v0 = 37.2; "16"; angle = 1["-u"]()["*"](pi)["/"](180); "18"; xvals = RS_list_decorate([]); "19"; yvals = RS_list_decorate([]); "20"; zvals = RS_list_decorate([]); "23"; Object.defineProperties(forcex, { __argnames__: { value: ["vx","vy","vz",] } }); "30"; Object.defineProperties(forcey, { __argnames__: { value: ["vx","vy","vz",] } }); "37"; Object.defineProperties(forcez, { __argnames__: { value: ["vx","vy","vz",] } }); "45";

    Object.defineProperties(RK4, {
      __argnames__: { value: ["x","y","z","vx","vy","vz",] } });


    "92";
    x = 0;
    "93";
    y = 0.15["-u"]();
    "94";
    z = 2;
    "95";
    vx = v0["*"](cos(angle));
    "96";
    vy = 0;
    "97";
    vz = v0["*"](sin(angle));
    "99";
    scene1 = RS_interpolate_kwargs.call(__this, display, [RS_desugar_kwargs({ title: "Mechanics of Baseball", x: 0, y: 0, width: 750, height: 750, center: vector(18, 0, 3["-u"]()), background: [0,0,0,],
      forward: vector(1, 0.09["-u"](), 0.2["-u"]()), range: 5, fov: pi["/"](20) }),]);
    "103";
    floor = RS_interpolate_kwargs.call(__this, box, [RS_desugar_kwargs({ pos: vector(9, 0, 0), length: 13, height: 0.1, width: 3, color: vector(0, 1, 0) }),]);
    "104";
    mound = RS_interpolate_kwargs.call(__this, cylinder, [RS_desugar_kwargs({ pos: vector(0, 0, 0), axis: vector(0, 0.1, 0), radius: 2.7432, color: vector(1, 1, 0) }),]);
    "105";
    rubber = RS_interpolate_kwargs.call(__this, box, [RS_desugar_kwargs({ pos: vector(0, 0.2, 0), length: 0.1524, width: 0.6096, height: 0.01, color: vector(1, 1, 1) }),]);
    "106";
    strike_zone1 = RS_interpolate_kwargs.call(__this, box, [RS_desugar_kwargs({ pos: vector(18.4404, 1.06, 0), length: 0.05, height: 0.05, width: 0.4318, color: vector(0, 1, 1) }),]);
    "107";
    strike_zone2 = RS_interpolate_kwargs.call(__this, box, [RS_desugar_kwargs({ pos: vector(18.4404, 0.48, 0), length: 0.05, height: 0.05, width: 0.4318, color: vector(0, 1, 1) }),]);
    "108";
    strike_zone3 = RS_interpolate_kwargs.call(__this, box, [RS_desugar_kwargs({ pos: vector(18.4404, 0.77, 0.2159["-u"]()), length: 0.05, height: 0.58, width: 0.05, color: vector(0, 1, 1) }),]);
    "109";
    strike_zone4 = RS_interpolate_kwargs.call(__this, box, [RS_desugar_kwargs({ pos: vector(18.4404, 0.77, 0.2159), length: 0.05, height: 0.58, width: 0.05, color: vector(0, 1, 1) }),]);
    "110";
    ball1 = RS_interpolate_kwargs.call(__this, sphere, [RS_desugar_kwargs({ pos: vector(0, 2, 0.15), radius: 0.0365, make_trail: true, trail_type: "curve" }),]);
    "114"; return (function ___(__break) { var __more; var __loop = __cb(_, __frame, 0, 0, function __$main() { __more = false;
        var __1 = true; if (__1) {
          "115";
          return rate(2000, __cb(_, __frame, 212, 8, function __$main() {
            "117"; return (function ___(__break) { var __more; var __loop = __cb(_, __frame, 0, 0, function __$main() { __more = false;
                var __3 = (x < 18.5); if (__3) {
                  "118";
                  result = RK4(x, y, z, vx, vy, vz);
                  "119";
                  x = result[0];
                  "120";
                  y = result[1];
                  "121";
                  z = result[2];
                  "122";
                  vx = result[3];
                  "123";
                  vy = result[4];
                  "124";
                  vz = result[5];
                  "125";
                  xvals.append(x);
                  "126";
                  yvals.append(y);
                  "127";
                  zvals.append(z);
                  "128";
                  return rate(2000, __cb(_, __frame, 236, 12, function __$main() {
                    "129";
                    ball1.pos = vector(x, z, 1["-u"]()["*"](y)); while (__more) { __loop(); }; __more = true; }, true)); } else { __break(); } ; }); do { __loop(); } while (__more); __more = true; })(function __$main() { while (__more) { __loop(); }; __more = true; }); }, true)); } else { __break(); } ; }); do { __loop(); } while (__more); __more = true; })(_); });};Object.defineProperties(main, {
  __argnames__: { value: ["_",] }});

;$(function(){ window.__context = { glowscript_container: $("#glowscript").removeAttr("id") }; main(__func) })})()
//--><!]]></script>
</div>