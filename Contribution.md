If you want to contribute follow these steps:

1) clone this repo to your local computer, assume this is in directory `/path_to_package/reactive-set`
2) create indepenedend meteor app, assume in directory `/meteor_app`

3) Replace `/meteor_app/server/main.js` content by the following code

    import { Meteor } from 'meteor/meteor';
    import { ReactiveSet } from 'meteor/gustawdaniel:reactive-set'
    
    Meteor.startup(() => {
        let set = new ReactiveSet();
    
        let counter = 0;
    
        setInterval(function () {
            set.add(counter++);
        },1000);
    
        Tracker.autorun(function () {
            console.log(set.get())
        });
    
    });

4) Create packages directory and create symlink

    mkdir /meteor_app/packages
    ln -s /path_to_package/reactive-set /meteor_app/packages

5) Cd to meteor app and add package

    meteor add gustawdaniel:reactive-set

6) Run meteor

    meteor

[![meteor run](https://s9.postimg.org/stjj3uowv/Zrzut_ekranu_z_2017-12-28_23-48-15.png)](https://www.dropbox.com/s/e2i7fw8ncv892hy/rec_reduced.ogv?dl=1)

