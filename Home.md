   # Goal Setting Service

## Contents
   1. [Routes](https://github.com/NarayananWeInvest/Goal_Setting_Documentation/wiki/_new#routes)

## Routes
   #### namespace:
          namespace will prefix the URL path for the specified resources, and try to locate the controller under a module named in the same manner as the namespace.
   #### scope:
          scope will not include the given scope name in resource prefix. it provides various options to modify controller action , prefix and URI
          * module
          * path
          * as
**namespace vs scope** [ref](https://devblast.com/b/rails-5-routes-scope-vs-namespace)

   ### member:
           member acts on a single object.
   ### collections:
           Collection acts on multiple objects.

**member vs collection** [ref](https://prsanjay.wordpress.com/2015/08/20/difference-between-collection-route-and-member-route-in-ruby-on-rails/)

**routes.rb** 
 _line 3-39 (goal controller and constitution controller)_

          scope :goal_setting, defaults: { format: :json } do
            scope :api do
              namespace :v1 do
                scope "/investors/(:investor_id)" do
                  resources :goals, except: [:destroy, :new, :edit] do
                    member do
                      put :archive
                      post :constituents
                      get :holdings
                      get :proposal
                    end
                    resources :constituents, only: [:index]

                    collection do
                      post :create_general_investment_goal
                      get :existing_holdings
                      get :general_investing_goal
                      get :all
                      get :unscoped_goals
                      get :funded
                      get :all_meta
                      post :update_gi_initial_investment
                      get :info
                    end
                  end
                end
                resources :goals do
                  collection do
                    get :goal_list
                    get :goal_constituents
                    post :bulk_insert_gi_goal
                  end
                end
                resources :goals, only: [] do
                  collection {post :general_investing_goals}
                end


  1. The above piece of code explains about having **goal_setting** and **api** as scope because they are likely to remain unchanged in any modification to the application. **v1** is marked as namespace to differentiate any updates made to the applications, without affecting older versions. Establishing a **resourceful route** for **goals** controller under the scope **investors/(investor_id:)**. 
2. **constitutions** controller renders index action alone. line 30-39 falls directly under namespace v1, collection in goal controller handles multiple number of objects.

**routes.rb** 
 _line 40-45 (goal details controller)_
          
            resources :goal_details, only: [:index, :show] do
              collection do
                post "portfolio_activated"
                post "off_track_counter"
              end
            end
1. The above code for **goal details** controller signifies that it is made exclusively to handling multiple objects.

**routes.rb** 
 _line 46-49 (calculate return controller)_
           
            resources :calculate_returns do
              collection { post :calculate_expectation_return_band }
              collection { get :goal_expected_returns }
            end
1. The above code creates a resourceful route for **calculate returns** controller which includes two collection routes under namespace v1.

**routes.rb** 
 _line 50-56 (goal type controller and goal questions controller)_

            resources :goal_types do
              resources :goal_questions
                collection { get :risk_mappings }
                collection { get :risk_score_sales_scripts }
              end
            end
            get '/health', to: 'application#health'
1. The above code explains that the resourceful routes created for **goal questions** controller is nested under **goal types** controller, with two collection routes.
2. Last line in the above code depicts that the **/health** route is mapped to the controller **application** to action **health**.




           