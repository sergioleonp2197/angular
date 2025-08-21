# Medium Clone Standalone Angular (Explicado línea por línea)

Este documento te guía por los archivos clave del proyecto, explicando qué hace cada línea para que puedas aprender Angular 20 (standalone) con TypeScript.

## 1) src/main.ts

```1:7:/workspace/src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { AppComponent } from './app/app';

bootstrapApplication(AppComponent, appConfig)
  .catch((err) => console.error(err));
```
- `bootstrapApplication`: API moderna para iniciar apps standalone sin NgModule.
- `appConfig`: configuración global (providers, rutas, http, etc.).
- `AppComponent`: componente raíz.
- `bootstrapApplication(AppComponent, appConfig)`: arranca la app con ese componente y config.
- `.catch(...)`: loguea errores de arranque en consola.

## 2) src/app/app.config.ts

```1:13:/workspace/src/app/app.config.ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';

import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes),
    provideHttpClient()
  ]
};
```
- `ApplicationConfig`: tipo para la config de la aplicación.
- `provideBrowserGlobalErrorListeners()`: registra listeners globales de errores.
- `provideZoneChangeDetection(...)`: optimiza la detección de cambios con coalescing.
- `provideRouter(routes)`: registra el enrutador con las rutas definidas.
- `provideHttpClient()`: habilita `HttpClient` a toda la app.

## 3) src/app/app.routes.ts

```1:17:/workspace/src/app/app.routes.ts
import { Routes } from '@angular/router';
import { HomeComponent } from './pages/home';
import { PostDetailComponent } from './pages/post-detail';
import { WriteComponent } from './pages/write';
import { EditComponent } from './pages/edit';
import { LoginComponent } from './pages/login';
import { authGuard } from './guards/auth.guard';

export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'post/:id', component: PostDetailComponent },
  { path: 'write', component: WriteComponent, canActivate: [authGuard] },
  { path: 'edit/:id', component: EditComponent, canActivate: [authGuard] },
  { path:'login', component:LoginComponent },
  { path: '**', redirectTo: '' },
];
```
- `Routes`: tipo de la lista de rutas.
- Importa componentes para mapearlos a rutas.
- `authGuard`: guard que bloquea acceso sin login.
- Rutas básicas: inicio, detalle, escribir (protegida), editar (protegida), login y wildcard.

## 4) src/app/app.ts y app.html

```1:23:/workspace/src/app/app.ts
import { Component } from '@angular/core';
import { RouterModule, RouterOutlet } from '@angular/router';
import { AuthService } from './services/auth.service';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet,CommonModule,RouterModule],
  templateUrl: './app.html',
  styleUrl: './app.scss'
})
export class AppComponent {
  protected title = 'medium-clone';
  constructor(public auth:AuthService){}

  logout(){
    this.auth.logout();
    location.reload();
  }
}
```
- `standalone: true`: componente standalone sin NgModule.
- `imports`: módulos y componentes necesarios (router outlet para las páginas).
- `AuthService`: inyectado en el constructor para usar el estado de sesión.
- `logout()`: cierra sesión y recarga para resetear estado.

Plantilla:

```1:50:/workspace/src/app/app.html
<nav class="navbar navbar-expand-lg navbar-light bg-light px-4">
  <a class="navbar-brand fw-bold" routerLink="/">Medium Clone</a>
  <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarContent">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse justify-content-end" id="navbarContent">
    <ng-container *ngIf="auth.isLoggedIn(); else loggedOut">
      <ul class="navbar-nav align-items-center">
        <li class="nav-item me-3"><span class="navbar-text">👋 Hola, {{ auth.getUser() }}</span></li>
        <li class="nav-item me-2"><a routerLink="/write" class="btn btn-success">✍️ Escribir</a></li>
        <li class="nav-item"><button (click)="logout()" class="btn btn-outline-danger">Salir</button></li>
      </ul>
    </ng-container>
    <ng-template #loggedOut>
      <a routerLink="/login" class="btn btn-outline-primary">Iniciar sesión</a>
    </ng-template>
  </div>
</nav>
<router-outlet></router-outlet>
```
- Navbar con enlaces y controles según estado de login.
- `router-outlet`: donde se renderiza la página actual.

## 5) Modelos: src/app/models/post.model.ts

```1:19:/workspace/src/app/models/post.model.ts
export interface Comment {
  author: string;
  content: string;
  createdAt: Date;
  postId: number;
}

export interface Post {
  id: number;
  title: string;
  content: string;
  excerpt: string;
  author: string;
  createdAt: Date;
  tags?: string[];
  likes?: number;
  comments?: Comment[];
}
```
- Define tipos fuertes para comentarios y posts.

## 6) Servicios

### 6.1) AuthService (src/app/services/auth.service.ts)

```1:53:/workspace/src/app/services/auth.service.ts
import { Injectable } from "@angular/core";

@Injectable({providedIn:'root'})
export class AuthService{
  private readonly STORAGE_KEY = 'medium_user';

  login(username:string):void{
    localStorage.setItem(this.STORAGE_KEY,username);
  }

  logout():void{
    localStorage.removeItem(this.STORAGE_KEY);
  }

  getUser():string | null{
    return localStorage.getItem(this.STORAGE_KEY);
  }

  isLoggedIn(): boolean{
    return this.getUser()!== null;
  }
}
```
- Servicio singleton (`providedIn:'root'`).
- Persiste el usuario en `localStorage`.
- Expone helpers para sesión: `login`, `logout`, `getUser`, `isLoggedIn`.

### 6.2) PostService (src/app/services/post.service.ts)

```1:90:/workspace/src/app/services/post.service.ts
import { Injectable } from '@angular/core';
import { Post } from '../models/post.model';

const STORAGE_KEY = 'medium_posts';

@Injectable({ providedIn: 'root' })
export class PostService {
  addPost(post:Post){
    post.likes = post.likes ?? 0;
    this.posts.unshift(post);
    this.saveToStorage();
  }

  private posts: Post[] = [];

  constructor(){
    const saved = localStorage.getItem(STORAGE_KEY);
    this.posts = saved ? JSON.parse(saved) : this.getDefaultPosts();
  }

  private getDefaultPosts(): Post[]{
    return[
      {
        id: 1,
        title: 'Anunciando Angular 20',
        content: 'Texto completo del post...',
        excerpt: 'Descubre las novedades de Angular 20.',
        author: 'Admin',
        createdAt: new Date('2025-05-10'),
        tags:['Angular','Novedades']
      },
      {
        id: 2,
        title: 'Errores comunes con Signals',
        content: 'Texto completo del post...',
        excerpt: 'Evita estos errores al usar Signals.',
        author: 'DesarrolladorX',
        createdAt: new Date('2025-06-01'),
        tags:['Angular','Signals','Errores']
      }
    ]
  }

  private saveToStorage(){
    localStorage.setItem(STORAGE_KEY,JSON.stringify(this.posts));
  }

  getAll(): Post[] {
    return [...this.posts];
  }

  getById(id: number): Post | undefined {
    return this.posts.find(p => p.id === id);
  }

  updatePost(update:Post){
    const index = this.posts.findIndex(p => p.id === update.id);
    if(index > -1){
      this.posts[index] = {...update};
      this.saveToStorage();
    }
  }

  deletePost(id: number) {
    this.posts = this.posts.filter(p => p.id !== id);
    this.saveToStorage();
  }

  incrementLikes(id: number) {
    const post = this.getById(id);
    if (post) {
      post.likes = (post.likes || 0) + 1;
      this.saveToStorage();
    }
  }

  updateComment(postId:number, commentId:number,newText:string){
    const post = this.getById(postId);
    if(post && post.comments){
      const comment = post.comments.find(c=> c.postId === commentId);
      if (comment) {
        comment.content =newText;
        this.saveToStorage()
      }
    }
  }
}
```
- Gestiona posts en memoria y `localStorage`.
- Métodos CRUD básicos + likes y update de comentarios.

## 7) Guard: src/app/guards/auth.guard.ts

```1:8:/workspace/src/app/guards/auth.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

export const authGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);
  return authService.isLoggedIn() ? true : router.createUrlTree(['/login']);
};
```
- `inject(...)`: obtiene instancias sin constructor.
- Si hay login permite, si no redirige a `/login`.

## 8) Páginas (ejemplos rápidos)

Abre los archivos en `src/app/pages/*` para ver plantillas y lógica. El flujo general es:
- `home`: lista posts (usa `PostService.getAll()`).
- `post-detail`: muestra un post por id y sus comentarios.
- `write`: crea un nuevo post (protegida por guard).
- `edit`: edita post existente (protegida por guard).
- `login`: guarda username en `AuthService` para simular sesión.

## 9) Cómo ejecutar

- Instalar deps: `npm ci`
- Desarrollo: `npm start` y abre `http://localhost:4200`
- Producción: `npm run build` (resulta en `dist/medium-clone`)

## 10) Próximos pasos (ejercicios)

- Reemplazar `localStorage` por una API real usando `HttpClient`.
- Añadir `TagsService` y filtrado por etiquetas en `home`.
- Crear `Profile` y favoritos de posts.
- Añadir tests con `HttpClientTestingModule` para servicios.