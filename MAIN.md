this is a test

![](https://docs.google.com/drawings/d/1Bn8lHjqPn37eXY-a51_ZTm3qfIXK12hhsZSggwhw8Z4/pub?w=630&amp;h=432)

````````camera.drawPlanet(pos3d planet, double radius){```````
	```````double distance = pos3d.dist(camera, p);````````
	````````double theta    = arcsin(radius/distance);````````
	````````double x        = radius*sin(theta);````````
	````````double y        = radius*cos(theta);````````
	````````pos3d  center   = pos3d.lerp(planet, camera, x/distance);````````
	````````pos3d  normal   = pos3d.normalize(planet, camera);````````
	````````camera.buffer.add(circle(center, y, normal));````````
````````}````````

````````pos3d pos3d.lerp(pos3d a, pos3d b, double n){````````
	````````pos3d c=new pos3d(a.x*r + b.x*(1-r),````````
			  ````````a.y*r + b.y*(1-r),````````
			  ````````a.z*r + b.z*(1-r));````````
	````````return c;````````
````````}````````
