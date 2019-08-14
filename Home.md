Welcome to the note wiki!
https://themeselection.com/20-top-premium-free-material-design-admin-template/
https://fezvrasta.github.io/bootstrap-material-design/
https://jasonwatmore.com/post/2017/02/22/mean-with-angular-2-user-registration-and-login-example-tutorial#alert-component-html

import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders, HttpErrorResponse } from '@angular/common/http';
import { UserLogin } from '../_models/user.model';
import { Observable, throwError, BehaviorSubject } from 'rxjs';
import { Config } from 'src/_config/config';
import { map, catchError } from 'rxjs/operators';

@Injectable({
  providedIn: 'root'
})
export class AuthenticationService {
  private headers: HttpHeaders = new HttpHeaders();

  private currentUserSubject: BehaviorSubject<any>;
  public currentUser: Observable<any>;

  constructor(private http: HttpClient) {
    this.headers = this.headers.append('Accept', 'application/json')
      .append('Content-Type', 'application/json');

    this.currentUserSubject = new BehaviorSubject<any>(JSON.parse(localStorage.getItem('currentUser')));
    this.currentUser = this.currentUserSubject.asObservable();
  }

  public get currentUserValue(): any {
    return this.currentUserSubject.value;
  }

  /**
   * @param user;
   */
  userLogin(user: UserLogin): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/login', user, { headers: this.headers })
      .pipe(catchError(this.errorHandler),
        map(userData => {
          if (userData && userData.bearer) {
            localStorage.setItem('token', userData.bearer);
            localStorage.setItem('currentUser', JSON.stringify(userData));

            this.currentUserSubject.next(userData);
          }
          return userData;
        }));
  }

  errorHandler(respError: HttpErrorResponse) {
    if (respError.error instanceof ErrorEvent) {
      console.error('Client Side Error: ' + respError);
    } else {
      console.error('Server Side Error: ' + respError);
    }
    return throwError(respError || 'Server Downgrade Error');
  }
}


import { Injectable } from '@angular/core';
import { Router, CanActivate, ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';
import { AuthenticationService } from '../_services/authentication.service';

@Injectable()
export class AuthGuard implements CanActivate {

    constructor(
        private router: Router,
        private authenticationService: AuthenticationService
    ) { }

    canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot) {
        const currentUser = this.authenticationService.currentUserValue;
        if (JSON.parse(localStorage.getItem('currentUser')) || currentUser) {
            // authorised so return true
            return true;
        } else {
            // not logged in so redirect to login page with the return url
            this.router.navigate(['/login'], { queryParams: { returnUrl: state.url } });
            return false;
        }
    }
}

providers: [
    {provide: LocationStrategy, useClass: PathLocationStrategy},
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders, HttpErrorResponse } from '@angular/common/http';
import { Observable, BehaviorSubject } from 'rxjs';
import { Config } from 'src/_config/config';
import { ChangePasswordModel } from 'src/_models/user.model';
import { catchError, map } from 'rxjs/operators';
import { UpdateUserModel } from '../_models/update.user.model';
import { throwError } from 'rxjs';
import { InitiatePropertyBuyModel } from '../_models/initiate-property-buy-model';
import { GetBuyerPropertyModel } from '../_models/get-buyer-property.model';

@Injectable({
  providedIn: 'root'
})
export class UserService {
  userToken: string;
  public headers: HttpHeaders = new HttpHeaders();
  public headersFormData: HttpHeaders = new HttpHeaders();
  /**
   * @author amarjeet rao;
   * @param http ;
   */

  private payment_status = {};
  private user_Basic_Details = {};
  private startDateSubject: BehaviorSubject<any>;
  public startDate: Observable<any>;

  public getBuyerPropertyModel: GetBuyerPropertyModel = new GetBuyerPropertyModel();

  constructor(private http: HttpClient) {
    this.headers = this.headers
      .append('Accept', 'application/json')
      .append('Content-Type', 'application/json')
      .append('Authorization', 'Bearer ' + localStorage.getItem('token'));

    this.headersFormData = this.headersFormData
      .append('Authorization', 'Bearer ' + localStorage.getItem('token'));

    localStorage.setItem('timeZone', 'Asia/Kolkata')
    this.startDateSubject = new BehaviorSubject<any>(localStorage.getItem('timeZone'));
    this.startDate = this.startDateSubject.asObservable();

  }

  public get currentDateValue(): any {
    return this.startDateSubject.value;
  }

  /**
   * 
   * @param option 
   * @param value 
   */
  setForBuyerPropertiesPaymentOption(option: any, value: any) {
    this.payment_status[option] = value;
  }

  getForBuyerPropertiesPaymentOption() {
    return this.payment_status;
  }

  setForUserBasicDetailsOption(details: any, value: any) {
    this.user_Basic_Details[details] = value;
  }

  getForUserBasicDetailsOption() {
    return this.user_Basic_Details;
  }

  /**
   * @method UserLogout
   * @author amarjeet rao
   */
  userLogout(): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/logout', {}, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  /**
   * @method FirstTimeChangePasswordByUserAfterLogin
   * @author amarjeet rao;
   * @param objModel ;
   */
  changeUserPassword(objModel: ChangePasswordModel): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/change-password', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }
  /**
   * @method fetchBuyerDetails
   * @author amarjeet rao;
   * @param obj ;
   */
  getBuyerDetails(obj: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/get-details', obj, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }
  /**
   * @method UpdateBuyerDetails
   * @author amarjeet rao;
   * @param objModel ;
   */
  getUpdateBuyerDetails(objModel: UpdateUserModel): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/upload-details', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }
  /**
     * @method BuyerBasicDetails
     * @author amarjeet rao;
     * @param objModel ;
     */
  getBuyerBasicDetails(objModel: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/get-basic-details', objModel, { headers: this.headers })
      .pipe(map(responseData => {
        if (responseData.status === true) {
          localStorage.setItem('timeZone', responseData.data.country_code);
          this.startDateSubject.next(responseData.data.country_code);
        }
        return responseData;
      }), catchError(this.errorHandler));
  }
  /**
     * @method UserPasswordResetWithoutLogin
     * @author amarjeet rao;
     * @param objModel ;
     */
  getUserPasswordReset(objModel: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/reset-password', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  getBuyerProperty(): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/get-buyer-property', {}, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  getBuyerPropertiesDetails(model: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/get-buyer-properties', model, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }


  getPropertyListSellerData(objModel: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/get-property-list', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  getInitiatePropertyBuy(objModel: InitiatePropertyBuyModel): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/initiate-property-buy', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  getUpdatePaymentStatus(objModel: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/update-payment-status', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }
  buyerMakeReservePayment(objModel: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/resv-payment', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  getResvePaymentConfirm(objModel: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/resv-payment-confirm', objModel, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  uploadProfilePic(objModel: any) {
    return this.http.post<any>(Config.api_url + '/buyer/upload-profile-pic', objModel, { headers: this.headersFormData })
      .pipe(catchError(this.errorHandler));
  }
  downloadBISForm(): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/downlaod-BIS', {}, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }

  uploadAllReservedSaleDocuments(model: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/upload-buyer-docs', model, { headers: this.headersFormData })
      .pipe(catchError(this.errorHandler));
  }

  downloadUloadedbuyersDocuments(fileObject: any): Observable<any> {
    return this.http.post<any>(Config.api_url + '/buyer/download-buyer-docs', fileObject, { headers: this.headers })
      .pipe(catchError(this.errorHandler));
  }
  errorHandler(respError: HttpErrorResponse | any) {
    if (respError.error instanceof ErrorEvent) {
      console.error('Client Side Error: ' + respError);
    } else {
      console.error('Server Side Error: ' + respError);
    }
    return throwError(respError || 'Server Downgrade Error');
  }


}


.htaccess
RewriteEngine On  
# If an existing asset or directory is requested go to it as it is
RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -f [OR]  
RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -d  
RewriteRule ^ - [L]

# If the requested resource doesn't exist, use index.html
RewriteRule ^ /index.html  


Run PowerShell as Administrator

Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force
npm install -g npm-windows-upgrade
npm-windows-upgrade 


ng build --prod --aot --output-hashing=all

ng build --target=production --environment=prod --aot --build-optimizer -sourcemaps --stats-json


npm ERR! self signed certificate in certificate chain:
solution:

npm config set strict-ssl false

....................................................
for angular-in-memory-web-api 
npm install angular-in-memory-web-api --save
........................................................
npm install --global gulp-cli


..............................................................
Please follow these steps

1.Install Node.js® and npm if they are not already on your machine.

2.Then install the Angular CLI globally.(do it using cmd).
    $> npm install -g @angular/cli 
3.Create a new project (using cmd).
  ng new my-app 

 ng new mynewproject --ng4(to create angular4 project)

4. Serve the application
    Serve the application
    cd my-app
    ng serve --open
    
   it will start a virtual server at port  http://localhost:4200.
  
  if step 4 gives any error then follow the below steps.
 
1. Uninstall old version (use only cmd).
a.   If you're using Angular CLI beta.28 or less, you need to uninstall the angular-cli packages:
              npm uninstall -g angular-cli          # Remove global package
              npm uninstall --save-dev angular-cli  # Remove from package.json
b.   Otherwise, uninstall the @angular/cli packages:
           npm uninstall -g @angular/cli                # Remove global package
           npm uninstall --save-dev @angular/cli    # Remove from package.json
c.  Also purge the cache and local packages:
             rm -rf node_modules dist # Use rmdir on Windows
             npm cache clean
             npm cache clean --force

2. install the new version.
       npm install -g @angular/cli@latest          # Global package
       npm install --save-dev @angular/cli@latest  # Local package
       npm install                                 # Restore removed dependencies 

      (if it will not work then reinstall using  $ npm install -g @angular/cli   ).  

5.Install the http-server globally on your machine using the node package manager (npm) command line tool, this will allow you to run a web server from anywhere on your computer.

       npm install -g http-server



Download Git clone of quickstart
git clone https://github.com/angular/quickstart  my-proj


Generating and serving an Angular project via a development server

ng new PROJECT-NAME
cd PROJECT-NAME
ng serve
Navigate to http://localhost:4200/. The app will automatically reload if you change any of the source files.

You can configure the default HTTP host and port used by the development server with two command-line options :

ng serve --host 0.0.0.0 --port 4201

Generating Components, Directives, Pipes and Services

You can use the ng generate (or just ng g) command to generate Angular components:

ng generate component my-new-component
ng generate component my-new-component # using the alias

# components support relative path generation
# if in the directory src/app/feature/ and you run
ng generate component new-cmp

# your component will be generated in src/app/feature/new-cmp
# but if you were to run
ng generate  component ../newer-cmp

# your component will be generated in src/app/newer-cmp
# if in the directory src/app you can also run
ng generate  component feature/new-cmp

# and your component will be generated in src/app/feature/new-cmp
You can find all possible blueprints in the table below:

Scaffold	Usage
Component	ng generate  component my-new-component
Directive	ng generate  directive my-new-directive
Pipe	        ng generate  pipe my-new-pipe
Service	        ng generate  service my-new-service
Class	        ng generate  class my-new-class
Guard	        ng generate  guard my-new-guard
Interface	ng generate  interface my-new-interface
Enum	        ng generate  enum my-new-enum
Module	        ng generate  module my-module
Module&Routing  ng generate module my-module --routing

angular-cli will add reference to components, directives and pipes automatically in the app.module.ts. If you need to add this references to another custom module, follow this steps:

ng g module new-module to create a new module
call ng g component new-module/new-component
This should add the new component, directive or pipe reference to the new-module you've created.

Updating Angular CLI

If you're using Angular CLI 1.0.0-beta.28 or less, you need to uninstall angular-cli package. It should be done due to changing of package's name and scope from angular-cli to @angular/cli:

npm uninstall -g angular-cli
npm uninstall --save-dev angular-cli
To update Angular CLI to a new version, you must update both the global package and your project's local package.

Global package:

npm uninstall -g @angular/cli
npm cache clean
npm install -g @angular/cli@latest
Local project package:




ng serve --port 4401
ng serve --host 0.0.0.0 --disable-host-check // to disable local host
ng serve --host IN2-NOISR-PHP1 --disable-host-check //use machine name
ng serve --host 172.16.10.76 --disable-host-check
....................................................................
::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::



Note:  To remove the refresh problem. Kindly Add .htaccess (available in build).  And update
 
Apache2 file on given location:
/etc/apache2/sites-enabled
   
And add this code in 000-default.config  
 
# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
<Directory "/var/www/html">
    AllowOverride All
</Directory>
 ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
firebase: 
Install Firebase tools:
npm install -g firebase-tools

firebase --version

Open a terminal window and navigate to or create a directory for your site

Sign in to Google:
firebase login

$ firebase login
Initiate your project:

$ firebase init
Add your static files to your deploy directory (the default is public)

Deploy your website:

$ firebase deploy

Project Console: https://console.firebase.google.com/project/onlineshopping-47bda/overview
Hosting URL: https://onlineshopping-47bda.firebaseapp.com

https://api.myjson.com/bins/sudpr 
https://reqres.in/ 

speech to text
https://hassantariqblog.wordpress.com/2016/12/04/angular2-web-speech-api-speech-recognition-in-angular2/

https://in2itacademy.skillport.com/skillportfe/main.action
amarjeet.rao@in2ittech.com
find@2037

https://studio3t.com/whats-new/mongodb-index-strategy/


https://performancemanager10.successfactors.com/xi/ui/ect/pages/absence/timeOff.xhtml?_s.crb=%2be9P63pGLrgiJ1uonhNBpxKV164%3d


https://stackoverflow.com/questions/35499833/how-to-populate-second-select-according-to-first-select-option

https://stackoverflow.com/questions/32423348/angular-post-uploaded-file

java -Dserver.port=8081 -jar cats-dashboard-kpi-reporting-0.0.1-SNAPSHOT.jar

java -jar cats-dashboard-menu-0.0.1-SNAPSHOT.jar

mvn install -Dmaven.test.skip=true

clean compile install -DskipTests

"npm uninstall --save-dev angular-cli"
"npm install --save-dev @angular/cli@latest"
https://www.3pillarglobal.com/insights/performance-testing-of-a-restful-api-using-jmeter 

https://www.blazemeter.com/blog/getting-started-jmeter-basic-tutorial 

https://bit.ly/2vg5IDz

https://stackoverflow.com/questions/34808023/how-to-clear-template-cache


https://github.com/ashishyadav0019/pdfJS_angular4_Ts/blob/master/src/app/pdf-handler.service.ts

https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-16-04
sudo apt-get update 
sudo apt-get install apache2

systemctl restart apache2 
sudo service apache2 stop
sudo service apache2 restart


drwxr-xr-x 2 root root 4096 May 17 12:37 html
 
chmod -R 777 /var/www/html


tmux
tmux attach


IP wise routing
https://ipapi.co/#api 


ng build --prod --aot
ng serve --port 80 --aot
ng build --prod --aot --output-hashing=all
ng serve --host 172.31.21.92 --port 80 --public-host http://beta.koynce.com

https://learn.getgrav.org/advanced/yaml

 
Bank IFSC code verification.
https://ifsc.razorpay.com/UTIB0000723


