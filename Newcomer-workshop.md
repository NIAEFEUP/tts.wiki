This is a wiki page containing a guide about the workshop for newcomers.

The workshop will consist of you trying to solve the bugs that we introduced by design.

The goal is for you to get a better understanding of the workings inside of the project. 

Some of the steps of the workshop have hints with the goal of trying to make you better understand of what you need to do.

# 0. How to start?

1. `git clone git@github.com:NIAEFEUP/tts-fe.git`

2. `git checkout newcomer-workshop`

# 1. Selecting options is not working

The desired functionality is the one described in the video.

![2024-10-30 14-44-49](https://github.com/user-attachments/assets/2fc1bf29-f9af-4e91-a503-e58594032501)

**Hints**:

- You should find where a variable called `selectedOptions` is defined and understand what is wrong with its definition.

# 2. Changing option name is not working

![2024-10-30 15-04-49](https://github.com/user-attachments/assets/785639d0-090b-4690-9247-430dd51c55be)

# 3. When a course is selected in the `CoursePicker` the course units are not showing.

![2024-10-30-15-08-17](https://github.com/user-attachments/assets/27b84f15-8078-4fa7-bd79-47dd4920df14)

**Hints**:

- You should look at [this example](https://github.com/NIAEFEUP/tts-fe/blob/9a13f453fd4a311087909419943c5c3582d4141e/src/hooks/useVerifyCourseUnitHashes.tsx#L2), that uses the `useSwr` hook.

- You should create a file, for example, named `useCourseUnits.tsx` where you call the api endpoint which is `getCoursesByMajorId(Number(id))`

- This has the goal of understanding how to create a custom hook like it is specified [here](https://slides.niaefeup.pt/react-nextjs-workshop/#25)