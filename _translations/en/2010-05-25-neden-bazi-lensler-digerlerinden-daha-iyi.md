---
lang: en
original: neden-bazi-lensler-digerlerinden-daha-iyi
title: "Why Are Some Lenses Better Than Others?"
translated: 2026-12-10
---
This isn't an easy question to answer. But to start somewhere, I think we first need a good understanding of what a lens actually does and how it does it.

My goal with this post is to help anyone who'd like to understand the subject a little, without making things too complicated. But so you don't mistake me for some psychopathic do-gooder fairy in the grip of altruism and end up feeling guilty, I should say I'm writing this as much for myself as for you. I'm pulling together things that are scattered around in my head, and doing it in public in the hope that it might help others too (thus spoke Zarathustra).

There are, of course, many reasons why some lenses are better than others. But not all of them are within the scope of this post. I'll only be writing about the modeling and number-crunching side of things. So if you read it, read it for general interest, because I don't want you to think I'm promising more than that.

* * *

To start talking about how good a lens is optically, we need to understand the problems our hard-working friends the lenses run into as they try to do what's expected of them, and put ourselves in their shoes.

Before we begin, I'd like you to keep in mind throughout this post that what a lens is trying to do is re-create the three-dimensional real world we live in on a two-dimensional surface that, in most cases, is smaller than the real thing (in fact, this might be a very good moment to stop and think about that, and only continue once you've got it). As you can guess, that surface is the film in an analog camera, and the sensor in a digital one.

Optics is no laughing matter. Because what we know about optics and lenses goes back much further than cameras.

> Why does it go back so much further?
>
> Because optical instruments were widely used long before photography.
>
> Who used them?
>
> Those insufferable physicists who keep stuffing our heads with things.
>
> What did they use them for?
>
> Why, to build telescopes, look at the heavens and turn everyone's world upside down, and now and then to drive the clergy up the wall, of course :(

If you think about it, there's no real difference between what a telescope does and what a lens does: both try to bring light together at a point using optical components. And unfortunately both can only do it with a certain degree of accuracy. So the problems facing the lenses made for today's cameras were studied and identified a long time ago. In this post I'll try to explain, very, very superficially, where these problems come from and why they exist.

Before going on, let me repeat and answer the question I asked at the start of this section: what is a lens supposed to do?

We have three basic expectations of the projection an ideal lens creates:

  * Every ray of light coming from a point on the object being imaged should land on one, and only one, point on the film/sensor.
  * If the surface of the object being imaged is perpendicular to the optical axis, so should the image be; in other words, angles should be preserved.
  * The real object and the image of it the lens creates should be identical.

Those are our expectations in theory, but in reality, as the glass elements inside a lens bend light, they inevitably introduce certain errors into the image. So in real life no lens can fully meet all three expectations. Each of these errors is called an "_aberration_" (Eng.: _aberration_).

* * *

In total there are seven kinds of aberration that make the image a lens forms differ from reality.

The first five are the monochromatic aberrations, also known as the Seidel aberrations (meaning they don't depend on the wavelength (the color) of the light). The other two are the chromatic aberrations (meaning they come from different wavelengths not being treated the same way). I'll go through them one by one in a moment.

In short, lenses re-create the real world on a two-dimensional plane by bending light, but in the process certain optical aberrations creep in (or so they say). Why and how, we don't know yet.

Okay. To come at this from a slightly different direction, I'm going to make a sudden swerve (and those of you who dozed off just bumped your heads against the window (hehe)).

A gentleman by the name of Willebrord van Royen Snell comes up, in the 1800s, with a theory that will later be known as Snell's law:

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-snells_law_demo.jpg)

Snell's law says that when a ray of light passes from one medium into another with a different refractive index, n<sub>1</sub> and n<sub>2</sub> as above, the angles involved are related like this:

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-snells_law.png)

Physicists have been too busy with quantum mechanics, relativity, condensed matter physics, astrophysics and so on to bother it, so this law still stands, and in theory it's all you need to design a lens (in other words, if I design a lens element out of a material whose refractive index I know, I can work out from this formula alone how every ray of light that enters it will bend and where it will land behind it). But as you can guess, in practice there are a few obstacles...

Let's keep that in the back of our minds for now.

I'm sure everyone remembers the illustration below, where all the rays of light meet at a single point:

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-perfect_optic.png)

That's how we were taught it, but in reality it doesn't quite work that way; rays of light bent by a lens element never meet at a single point. Light's rosy little dance with the lens element above is yet another one of the dirty tricks the education system played on us :(

The pattern of rays above is just an approximation. In the literature it's called the "paraxial approximation" (="Gauss approximation", the "Gaussian approximation").

A lens element behaves most like the one above when every ray of light hitting its surface comes in at an angle of less than 10°. That's because, for values of θ in Snell's law below 10°, there's no real harm in assuming sin(θ) ≈ θ. But in real life, when rays of light are bent by spherical surfaces, instead of meeting at a single point they behave like this, for example, in the case above:

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-real_optic.png)

So aberrations are really nobody's fault; they're a natural consequence of the fact that a lens element's surface has to be convex -or concave- to be any use at all (and that's why lenses are made of so many elements: each one is there to correct the aberrations caused by the ones before it).

* * *

With Snell's law you can work out exactly how every ray of light hitting a lens surface will bend and where it will land, but once we assume sin(θ) ≈ θ in the formula, we end up predicting a lens with no optical errors at all, which has nothing to do with reality. If we calculated the true value of sin(θ) instead, we could model exactly the path every ray of light takes through a lens element, and see all the optical errors too. But that's a bit hard. Because calculating the true value of sin(θ) for any given θ isn't easy at all (to do it we use the Taylor series expansion of the sine function, and that series has infinitely many terms (see the expansion below)). That's why Snell's law involves a thorny calculation that can't be boiled down to simpler math. In other words, putting θ in place of sin(θ) in Snell's law makes for an easy calculation but a result that has nothing to do with reality, while using the true value of sin(θ) gives a very realistic result but comes with a very hard calculation.

If only we could turn Snell's sin(θ)'s into a sum that sits somewhere between treating them as θ, the way Gauss did, and calculating the true value of sin(θ), life would be so much easier. "_Wouldn't it be lovely to have a formula that's easy to calculate and still accurate enough to tell us what the image will look like after refraction_"... And that, so the story goes, was exactly the question nagging at Mr. Philipp Ludwig von Seidel in the mid-1800s (please note the 'so the story goes').

The crafty Mr. Seidel says: "_If I expanded the sin(x) function into a nice little series, I'd have this bouncing baby of an expression, stretching off to infinity, for calculating sin(x) for any given x_":

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-sin_serie.png)

Seidel goes on: "_To calculate the angle of refraction, Gauss took only the first term of this expansion (first order approximation) as the 'result' and did all his calculations with that; I wonder how much closer to reality I'd get if, to calculate the angle of refraction of every ray hitting the lens element, I used 'the first two terms' instead of just the first (third order approximation)_".

If you plot the sin(x) function itself, plain x, and the first two terms of the sin(x) series expansion, it's much easier to see how much better this approach is than the Gaussian approximation, which assumes sin(θ) ≈ θ:

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-firstvsthirdorder.png)

(At this point you might ask "_if the first two terms of the series get you this close, why not use the first three, or more?_". The answer is that with every term you add, the polynomials you have to deal with get complicated very fast ( they probably use much more accurate methods, but my knowledge of optical theory is limited, so I can't tell you "this is how they do it")).

In the end, Seidel uses this third-order expression to start working on lens elements and analyzing how they behave. He sorts the aberrations he runs into in his experiments into 5 groups. And he doesn't stop there: he also comes up with a numerical measure of how serious each of these 5 monochromatic errors is for any given lens element. Explaining that would mean explaining wavefront theory and how the coefficients are calculated, and given how I'm explaining things here, what you'd get out of it wouldn't be worth the trouble, so I'll skip it. But the thing to remember is that Seidel also came up with a polynomial, each term of which corresponds to one aberration, for calculating the total error of optical systems made of many lens elements (you can even put lens elements together in ZEMAX, for instance, and [calculate](http://www.zemax.com/kb/articles/119/1/How-Can-I-See-an-Overview-of-Aberrations-in-my-System/Page1.html) the total aberration figures for the system)(that said, these days big lens makers like Leica, Carl Zeiss, Sigma and Nikon probably use, instead of the Seidel polynomial, modern [Zernike polynomials](http://en.wikipedia.org/wiki/Zernike_polynomials) refined through their own research into closely guarded trade secrets, to calculate as precisely as possible the aberration produced by all the elements in a new lens; but I think Seidel offers a nicer path to understanding the theory behind it all, and why it became necessary to move from the "first order approximation" to the "third order approximation").

At last, I'm ready to talk about Seidel's aberrations.

* * *

Before getting into the monochromatic aberrations, also known in the literature as Seidel's 5 Aberrations, let me show you the ideal case (as you can see, rays coming in at different angles all successfully come into focus at a single point):

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-01_ideal.jpg)

  * Spherical aberration ("_spherical aberration_"): Spherical aberration happens because rays hitting the center of a lens element are bent less than rays hitting its edges, so the focal point gets smeared out along the lens axis. It doesn't distort the shape of the image, but it ruins its sharpness. So images from optical systems where spherical aberration hasn't been properly corrected come out soft. They'd tear you to pieces on Fotokritik. To really picture it from the image below, you have to think in three dimensions. If you think hard enough, you'll see that the whole problem comes from lens elements treating rays at their edges differently. That's exactly why photos get sharper as you stop down the aperture. Because the smaller the aperture, the more of the rays coming in at the edges get left out of the picture (I even found a video that explains it very nicely: <http://www.youtube.com/watch?v=E85FZ7WLvao> (notice how rays of light coming from a single point can't meet at a single point again after passing through different parts of the element)). That's why it's so hard to design lenses that can take sharp pictures wide open.

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-02_spherical_aberration.jpg)

  * Coma ("_coma_"): The second of Seidel's five aberrations... Coma means rays from objects on or near the optical axis of the element aren't handled properly. Objects on or near the axis, in plain words, objects on the side the element is "looking" at, project sharply, while things that aren't in the direction the element is looking, but still make it into the projection, come out distorted. If you think about it a bit, you can sense that this is a bigger problem for a wide-angle lens than for a telephoto. I found a very nice video on YouTube that shows what I'm trying to explain: <http://www.youtube.com/watch?v=EXmaY2txEBo>. [This](</images/neden-bazi-lensler-digerlerinden-daha-iyi-nh_MA__pin_coma.jpg>) image also illustrates coma well, and it'll mean more once you've watched the video. I should also mention that coma is the worst enemy of soft, creamy bokeh. How beautiful a lens's bokeh is depends directly on how precise and detailed the calculations were when the optical system was designed.

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-03_coma_aberration.jpg)

  * Astigmatism ("_astigmatism_"): I'd kiss the forehead of anyone who can look at the figure below and understand what astigmatism is. Because I stared and stared at it and didn't understand a thing. But I've found a nice way to explain it to you. So forget the figure and read this carefully (I'll leave the figure up, as a lesson to us all): Astigmatism is an aberration that comes down to rays hitting the element along the horizontal and vertical axes coming into focus at different points; the result is that, for example, the vertical line of a plus sign is sharp while the horizontal line is blurry. If it's a circle instead of a plus sign, it makes the circle look elliptical at the focal point.

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-04_astigmatism_aberration.jpg)

  * Field curvature ("_curvature of field_"): Unlike spherical aberration, coma and astigmatism, with this one the rays of light coming from a point do meet at a point. But as you move from the center towards the edges, the plane of focus gradually drifts away from the vertical. So sharpness gradually falls off as you move away from the center. And it's at its worst at the edges. Picture the image below, then imagine flicking that black arrow with your finger and spinning it 360 degrees around the axis of the element. As you picture it spinning, you can see that the focal point traveling along the black arrow traces out something like a dome. But the film or sensor is perfectly flat. Damn that flat sensor, I tell you.

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-05_cuvature_of_field_aberration.jpg)

  * Distortion ("_distortion_"): Each of these errors is corrected in turn. To test and correct field curvature, for instance, you first have to have corrected spherical aberration. Which makes distortion the last problem in line. Luckily, this universe has taught us that whoever comes last gets left out in the cold. Because it's easy to see why so many lenses come with distortion built in (the guys go "_meh, we fixed the first four, good enough. İrfan, call your brother Mehmet and tell him 'the lens is ready'_"). There are two main kinds of distortion, pincushion and barrel (the first distorts the image [like this](</images/neden-bazi-lensler-digerlerinden-daha-iyi-220px-Pincushion_distortion.svg.png>), the second [like this](</images/neden-bazi-lensler-digerlerinden-daha-iyi-220px-Barrel_distortion.svg.png>)). The cause is that the element magnifies differently at its center than at its edges. In the first, magnification increases towards the edges (giving a concave look), while in the second it decreases away from the center (giving a convex look) Nikon's 18-200mm lens, for instance, not only failed to solve this problem, but at some focal lengths you could even get a hybrid of the two. Which is why I wouldn't recommend it to anyone, and got rid of mine at the first opportunity. The more you learn about all this, the more clearly you see why a zoom with such a huge range can't deliver outstanding performance.

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-06_distortion_aberration.jpg)

Those are the monochromatic ones among the natural lens aberrations that Mr. Seidel uncovered by setting aside Gaussian optics' sin(θ) ≈ θ assumption and including the second polynomial term of the sine's Taylor expansion in the calculation of the angle of refraction. But there are also chromatic aberrations, which come down to different wavelengths of light slowing down by different amounts as they pass through a lens element.

The first of these is longitudinal chromatic aberration ("_longitudinal chromatic aberration_"). It's when, as the figure once again fails to show very well, some wavelengths land in front of or behind the focal point after being bent:

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-07_longitudinal_chromatic_aberration.jpg)

The other is lateral chromatic aberration ("_lateral chromatic aberration_"). This is when some wavelengths land below, above, to the right or to the left of the focal point after being bent (in fact, depending on where the object is in the frame, it creates a circular spread growing outward from the axis).

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-08_lateral_chromatic_aberration.jpg)

Chromatic aberrations show up as color fringing problems like [this](</images/neden-bazi-lensler-digerlerinden-daha-iyi-800px-Purple_fringing.jpg>) or [this](</images/neden-bazi-lensler-digerlerinden-daha-iyi-Chromatic_aberration_comparison.jpg>) or, especially, [this](</images/neden-bazi-lensler-digerlerinden-daha-iyi-800px-Chromatic_aberration_1_14_2009.jpg>). I also found another great video on YouTube that shows how chromatic aberration happens: <http://www.youtube.com/watch?v=yOR4WHgRfvI>. As you can see in it, chromatic aberration, like many of the others, is stronger when the aperture is wide open.

* * *

Okay. So is the accuracy of these calculations the only reason some lenses are better than others? Of course not.

Obviously, alongside the precision of the calculations, two other things are just as important in designing optical systems free of the errors above: materials and build quality.

But personally, I don't think the metallurgical engineering side of things varies all that much among today's leading lens makers. I'd say it's very likely that the biggest factor in a lens's quality today is the polynomials used to accurately predict the total aberration when modeling an optical system made of several lens elements (I think it would be naive to assume that big lens makers like Leica, Zeiss, Nikon, Canon and Sigma don't include 5th-order, even 7th-order polynomials of Snell's law in their modeling, and just use plain Zernike or Seidel polynomials). While writing this post I kept thinking how much fun it would be to work on optics, to formulate the problem with evolutionary algorithms and try to improve existing lens designs. I'm sure there are people out there who know far more about all this than I do. If they happen by, maybe they'll share what they know.

As for me, when I decided to write this post I didn't sit idle, and [asked](http://twitter.com/merenbey/status/14634825581) people on Twitter "_why are some lenses better than others?_". Some very sharp answers came in, and all of the ones below are right in one way or another:

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw02.png)](http://twitter.com/YagmurAkgun)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw03.png)](http://twitter.com/serkanaltuntas)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw04.png)](http://twitter.com/ykyuce)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw05.png)](http://twitter.com/asbicakci)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw06.png)](http://twitter.com/ozguruzden)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw07.png)](http://twitter.com/AliIsingor)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw08.png)](http://twitter.com/iyiinsan)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw09.png)](http://twitter.com/ahmetz)

Eren Türkay and Yalçın Aydın, on the other hand, showed no mercy and hit the bullseye in 140 characters (when you see this much explained in 140 characters, you're ashamed of having written this whole post):

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw01.png)](http://twitter.com/erenturkay)

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw10.png)](http://twitter.com/yalcinaydin)

But the **most correct** answer to why some lenses are better than others came from Gökçen, who is today's grand champion.

This is the champion's crown I made for Gökçen out of all the champion's ribbons I've collected so far:

![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-birincilik_taci.png)

And this is the answer that won Gökçen the crown:

[![](/images/neden-bazi-lensler-digerlerinden-daha-iyi-tw11.png)](http://twitter.com/gokcen)

Yes. Very true. Because using lenses made of glass that wasn't slaughtered according to Islamic rules is not really permissible.
