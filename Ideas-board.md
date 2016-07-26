# Architecture

    class Graphics
    {
    private:
        std::unordered_map<Buffers> objects;
    public:
        std::shared_ptr<Buffers> getBuffers(std::string identifier)
        {
            //return pointer to buffer struct
        }

        void Draw(Camera& cam, GameObject& object)
        {
             cam.frustumCheck(object);
             object.Draw();
        }
    };

    struct Buffers
    {
        VertexBuffer vb;
        IndexBuffer ib;
    };

    class GraphicsComponent
    {
    private:
        std::shared_ptr<Buffers> buffers;
        Matrix worldMatrix;
        //.... 
    public:
        void Draw();
    }

    class GameObject
    {
    private:
        GraphicsComponent graphics;
    public:
        void Draw()
        {
             graphics.Draw();
        }
    }

Have a KD tree of GameObjects which store a hash of the graphics component, and have the Graphics class store all of the actual render stuff in a std::unordered_map, to be referenced by an id of the objects. This will deal with instancing and whatnot.