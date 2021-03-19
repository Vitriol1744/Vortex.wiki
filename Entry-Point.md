### First: You have to create class which derives from Vortex::Application:
`class Game : public Vortex::Application {}`

### Second: You Have to implement function"Application* Vortex::CreateApplication()" which should return pointer to object of above class
`
Vortex::Application* Vortex::Application::CreateApplication()
{
    return new Game();
}
`

## Done