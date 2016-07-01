Welcome to the score-app-rest wiki!

General info about api**************************************************
/*
 * Smygmis_web_server 2016
 * ©Ville Hernesniemi
 * Made with node.js, mysql, fs, express
 *
 * Use Accestoken as a header the following way:
 * {Accestoken : "30535045103169976"}
 *
 * Aquire valid Accestoken for a session from /log_in
 *
 * /log_in and /create_user dont need the header. All other
 * api requests will be blocked without proper header.
 */

api endpoint list*******************************************************
/*
 *  api endpoints start here.
 *  
 *  current list of endpoints:
 *     /me
 *     /create_user
 *     /log_in
 *     /getListOfOtherUsers
 *     /getListOfMyGames  
 *     /createGameRoom
 *     /getListOfGamesToJoin
 *     /joinGame 
 */

To do list***************************************************************
/*         
 *     /addPlayerToRoom
 *     /updateScore  
 *     
 *     proper access token instead of ghetto token
 *     serve over https instead of http
 *     games with more that 2 payers
 *     tournaments
 *     leagues
 *     email notifications
 *     profile picture      
 */ 
