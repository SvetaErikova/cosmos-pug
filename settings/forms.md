`** Попапы
Код для открытия попапов лучше добавлять после загрузки main.js

*** Попап с уведомлениями 

чтобы показать используется конструкция
попап не блокирует скролл страницы

PopupManager.open('popup_for_notification', { title: b.dataset.notification_title, text: '', type: 'success', autoClose: 3000 })

title - Текст заголовка попапа
text - Текст описания попапа
type - тип уведомления, добавляет класс и иконку 
  - success
  - info
  - error
  - warning
    
autoClose - закрывается ли попап по таймауту автоматически черех указанное время (например 3000 - 3000 милисекунд (3сек))


Например, 
при успешной отправке формы на сайте должно выводиться сообщение:

PopupManager.open('popup_for_notification', { title: 'Сообщение успешно отправлено', text: 'Наши менеджеры свяжутся с вами в ближайшее время', type: 'success', autoClose: 3000 })

а при ошибке 
PopupManager.open('popup_for_notification', { title: 'Что-то пошло не так', text: 'Проверьте правильность заполнения или попробуйте позже', type: 'error' }) - и не закрывается автоматически, пока пользователь сам не закроет
`
  
Чтобы открыть информационное  уведомление вместе со страницей на всех страницах:

window.addEventListener('load', ()=>{
  PopupManager.open('popup_for_notification', { title: 'Бассейн закрыт на ремонт', text: '', type: 'info' }) 
})

Чтобы открыть информационное 1 раз на сессию ( пока пользователь полностью не закроет сайт, только на первой странице, которую откроет ):
window.addEventListener('load', ()=>{
   if ( sessionStorage.getItem('popState') !== 'shown' ) {
    PopupManager.open('popup_for_notification', { title: 'Бассейн закрыт на ремонт', text: '', type: 'info' })
    sessionStorage.setItem('popState','shown')
  }
})

Чтобы открыть информационное 1 раз на сессию ( пока пользователь не скинет кеш или не зайдет через инкогнито ):
window.addEventListener('load', ()=>{
if ( localStorage.getItem('popState') !== 'shown' ) {
PopupManager.open('popup_for_notification', { title: 'Бассейн закрыт на ремонт', text: '', type: 'info' })
localStorage.setItem('popState','shown')
}
})


Чтобы открыть информационное 1 раз на сессию ( пока пользователь полностью не закроет сайт ), но через некоторый таймаут (1сек):
window.addEventListener('load', ()=>{
if ( sessionStorage.getItem('popState') !== 'shown' ) {
  setTimeout(()=>{
    PopupManager.open('popup_for_notification', { title: 'Бассейн закрыт на ремонт', text: '', type: 'info' })
    sessionStorage.setItem('popState','shown')},1000)
  }
})
