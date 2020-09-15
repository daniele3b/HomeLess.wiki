# QUESTION MANAGEMENT API'S

## GET /getQuestion/:question_id/:service/:language
It allows to take the question with a given id, specified by question_id's parameter, of a specified service and language, if it exists.

## GET /getTreeFrom/:question_id/:service/:language
It allows to take the tree starting from a question with a given quetion_id of a specified service and language, if it exists..

## GET /getPath/from/:questionStartId/to/:questionEndId/:service/:language
It allows to take a tree path starting from a question with a questionStartId to a question with a questionEndId of a specified service and language, if it exists.

## GET /getRemovableQuestions/:service/:language
It allows to take all removable questions of a specified service and language, if they exist.

## POST /addQuestion/:service/:language
It allows to insert a new question of a certain service and language in DB.

## DELETE /removeQuestion/:question_id/:service/:language
It allows to remove the subtree starting from a question with a given question_id of a specified service and language, if it exists.

## PUT /modifyQuestion/:question_id/:service/:language
It allows to modify a question with a given question_id of a specified service and language, if it exists.